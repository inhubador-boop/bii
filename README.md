use anchor_lang::prelude::*;

declare_id!("TrustBurn11111111111111111111111111111111");

#[program]
pub mod trust_burn_protocol {
    use super::*;

    /// Crea una nueva wallet para el usuario
    pub fn create_wallet(ctx: Context<CreateWallet>) -> Result<()> {
        let wallet = &mut ctx.accounts.wallet;

        wallet.owner = ctx.accounts.user.key();
        wallet.validated_balance = 0;
        wallet.dumper_score = 0;
        wallet.total_burned = 0;
        wallet.total_rewards = 0;

        emit!(WalletCreated {
            owner: wallet.owner,
            timestamp: Clock::get()?.unix_timestamp,
        });

        Ok(())
    }

    /// Quema tokens y calcula recompensas basadas en trust score
    pub fn burn_token(
        ctx: Context<BurnToken>,
        amount: u64,
        liquidity_locked: bool,
        holder_concentration: u8,
        audit_passed: bool,
        volume_manipulation: bool,
        blacklisted: bool,
        project_age_days: u16,
    ) -> Result<()> {
        require!(amount > 0, ErrorCode::InvalidAmount);
        
        let wallet = &mut ctx.accounts.wallet;

        // Cálculo del Trust Score
        let trust_score = calculate_trust_score(
            liquidity_locked,
            holder_concentration,
            audit_passed,
            volume_manipulation,
            blacklisted,
            project_age_days,
        );

        // Multiplicador basado en dumper score
        let multiplier = calculate_multiplier(wallet.dumper_score);

        // Cálculo de recompensa (1% burn ratio)
        let base_reward = amount
            .checked_div(100)
            .ok_or(ErrorCode::CalculationOverflow)?;

        let reward = base_reward
            .checked_mul(trust_score as u64)
            .and_then(|r| r.checked_mul(multiplier))
            .and_then(|r| r.checked_div(10000)) // Dividir por 100 * 100
            .ok_or(ErrorCode::CalculationOverflow)?;

        // Actualización de wallet con overflow checks
        wallet.validated_balance = wallet
            .validated_balance
            .checked_add(reward)
            .ok_or(ErrorCode::CalculationOverflow)?;

        wallet.total_burned = wallet
            .total_burned
            .checked_add(amount)
            .ok_or(ErrorCode::CalculationOverflow)?;

        wallet.total_rewards = wallet
            .total_rewards
            .checked_add(reward)
            .ok_or(ErrorCode::CalculationOverflow)?;

        emit!(TokenBurned {
            user: wallet.owner,
            amount_burned: amount,
            trust_score,
            multiplier,
            reward,
            timestamp: Clock::get()?.unix_timestamp,
        });

        Ok(())
    }

    /// Simula un evento de dumping
    pub fn simulate_dumping(
        ctx: Context<SimulateDumping>,
        amount: u64,
        fast_sell: bool,
    ) -> Result<()> {
        require!(amount > 0, ErrorCode::InvalidAmount);
        
        let wallet = &mut ctx.accounts.wallet;

        require!(
            wallet.validated_balance >= amount,
            ErrorCode::InsufficientBalance
        );

        wallet.validated_balance = wallet
            .validated_balance
            .checked_sub(amount)
            .ok_or(ErrorCode::CalculationOverflow)?;

        if fast_sell {
            wallet.dumper_score = wallet.dumper_score.saturating_add(20).min(100);
        }

        emit!(DumpingEvent {
            user: wallet.owner,
            amount_sold: amount,
            new_dumper_score: wallet.dumper_score,
            fast_sell,
            timestamp: Clock::get()?.unix_timestamp,
        });

        Ok(())
    }
}

// =========================================================
// FUNCIONES AUXILIARES
// =========================================================

fn calculate_trust_score(
    liquidity_locked: bool,
    holder_concentration: u8,
    audit_passed: bool,
    volume_manipulation: bool,
    blacklisted: bool,
    project_age_days: u16,
) -> i32 {
    let mut score: i32 = 100;

    if !liquidity_locked {
        score -= 30;
    }
    if holder_concentration > 40 {
        score -= 20;
    }
    if !audit_passed {
        score -= 15;
    }
    if volume_manipulation {
        score -= 20;
    }
    if blacklisted {
        score -= 50;
    }
    if project_age_days < 30 {
        score -= 10;
    }

    score.max(0)
}

fn calculate_multiplier(dumper_score: u8) -> u64 {
    match dumper_score {
        90..=100 => 10,
        70..=89 => 30,
        50..=69 => 50,
        30..=49 => 70,
        _ => 100,
    }
}

// =========================================================
// ACCOUNTS
// =========================================================

#[derive(Accounts)]
pub struct CreateWallet<'info> {
    #[account(
        init,
        payer = user,
        space = 8 + Wallet::INIT_SPACE,
        seeds = [b"wallet", user.key().as_ref()],
        bump
    )]
    pub wallet: Account<'info, Wallet>,

    #[account(mut)]
    pub user: Signer<'info>,

    pub system_program: Program<'info, System>,
}

#[derive(Accounts)]
pub struct BurnToken<'info> {
    #[account(
        mut,
        has_one = owner @ ErrorCode::Unauthorized
    )]
    pub wallet: Account<'info, Wallet>,

    pub owner: Signer<'info>,
}

#[derive(Accounts)]
pub struct SimulateDumping<'info> {
    #[account(
        mut,
        has_one = owner @ ErrorCode::Unauthorized
    )]
    pub wallet: Account<'info, Wallet>,

    pub owner: Signer<'info>,
}

// =========================================================
// WALLET STATE
// =========================================================

#[account]
#[derive(InitSpace)]
pub struct Wallet {
    pub owner: Pubkey,
    pub validated_balance: u64,
    pub dumper_score: u8,
    pub total_burned: u64,
    pub total_rewards: u64,
}

// =========================================================
// EVENTS
// =========================================================

#[event]
pub struct WalletCreated {
    pub owner: Pubkey,
    pub timestamp: i64,
}

#[event]
pub struct TokenBurned {
    pub user: Pubkey,
    pub amount_burned: u64,
    pub trust_score: i32,
    pub multiplier: u64,
    pub reward: u64,
    pub timestamp: i64,
}

#[event]
pub struct DumpingEvent {
    pub user: Pubkey,
    pub amount_sold: u64,
    pub new_dumper_score: u8,
    pub fast_sell: bool,
    pub timestamp: i64,
}

// =========================================================
// ERRORS
// =========================================================

#[error_code]
pub enum ErrorCode {
    #[msg("Insufficient validated balance")]
    InsufficientBalance,

    #[msg("Invalid amount: must be greater than 0")]
    InvalidAmount,

    #[msg("Calculation overflow")]
    CalculationOverflow,

    #[msg("Unauthorized: you are not the wallet owner")]
    Unauthorized,
}
