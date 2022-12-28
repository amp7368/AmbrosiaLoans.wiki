# Loans Employee

## /loan

-   ### `/loan create [profile_name]`
    Take out a loan for a client
-   ### `/loan payback [profile_name] [emeralds]`
    Payback some or all of a loan (highest interest loans first) for a client
-   ### `/loan paid [profile_name] [loan_id]`
    Mark a loan as fully paid
-   ### `/loan freeze [profile_name] [loan_id]`
    Manually mark a loan as frozen
-   ### `/loan unfreeze [profile_name] [loan_id]`
    Manually mark a loan as unfrozen. Will refreeze automatically if beyond the frozen date

## /invest

-   ### `/invest create [profile_name]`
    Make an investment for a client
-   ### `/invest withdraw [profile_name] [emeralds]`
    Withdraw some or all of a current investment

## /account

-   ### `/account create [profile_name] (discord)`
    Create a profile for a player
    This will link a player's Minecraft account by [profile_name] if a matching account was found.
    Optionally, link a player's discord in the same command
-   ### `/account link discord [profile_name] [discord]`
    Link a profile with the player's Discord
-   ### `/account link minecraft [profile_name] [minecraft]`
    Link a profile with the player's Minecraft
-   ### `/account view [profile_name]`
    Show a player's profile
