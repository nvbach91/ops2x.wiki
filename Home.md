# Heet report
This guide will help you through the process of creating new report files

Note: If today's month is 04/2019 (`m-0`) then `m-1` is 03/2019 and `m-2` is 02/2019, etc.

## Steps to create heet report
- Prepare the previous report files 
  - make a copy of the report file from `m-2` and rename it to `m-1`, then open it
  - here, we have `m-3`, `m-2`, `Transition YES NO`, `Accounts`, `Yearly Payment overview` sheets
  - rename sheet `m-2` to `m-1` and then `m-3` to `m-2`.
- In `Yearly Payment overview` sheet, **copy values** from the `m-2` column to the same column - so that the values become static.
- **Copy values** YES/NO from sheet `Transition YES NO` from columns `NOPQRS` to columns `BCDEFG` in the same sheet.
- **Copy values** from sheet `m-1` to sheet `m-2`.
- Export new CSV data file from `m-1` from partners interface.
- **Copy values** from this CSV data file to sheet `m-1`.
- **Copy values** YES/NO from sheet `m-1` to the `Transition YES NO` sheet into columns `HIJKLM`.
- Check the number of POS of `m-2` sheet and `m-1` sheet. If `m-1` sheet has more POS than `m-2` sheet, find the new IDs at the end of the `m-1` sheet and use them to:
  - extend the `Transition YES NO` sheet, 
  - extend the `Accounts` sheet, and 
  - extend the `Yearly Payment overview` sheet.
- The reward amount should be updated in the box in `Accounts` sheet. Here, check unit prices in the reward reference table if they are still valid.
- Update the `Yearly Payment overview` sheet by adding values to the next blank column for the current month using the formula `=SVYHLEDAT([@id];Tabulka4;9;NEPRAVDA)`
- In the `Yearly Payment overview` sheet, check the last column for sum greater than the maximum claimable amount, which is `1050`
