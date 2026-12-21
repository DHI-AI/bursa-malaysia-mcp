---
name: bursa-malaysia
description: >-
  Look up companies listed on Bursa Malaysia (KLSE) through DHI-AI's MCP server:
  find a company, read its announcements to the exchange and their full text, and
  get its PATAMI, audit opinion, PN17 status and director changes. Use whenever
  Bursa Malaysia, KLSE, a Malaysian listed company, its announcements or filings,
  PATAMI, PN17, its auditor or its board changes come up.
---

# Bursa Malaysia company data (DHI-AI)

The `dhi-bursa` MCP server bundled with this plugin is DHI-AI's hosted service for
companies listed on Bursa Malaysia. It reads announcements the companies made to the
exchange, and key figures DHI-AI has read out of them and checked. DHI-AI runs it
independently; it is not operated by Bursa Malaysia. All 10 tools only read data.

## Before you act

1. **Find the company first.** Call `dhi_search_company` with a name, ticker or stock
   code. Every other tool needs the `company_id` it returns. If several companies
   match, ask the user which one they mean; never guess.
2. **Never invent ids.** `disclosure_id` (for example `A01189973`) comes from
   `dhi_list_announcements`, and `document_id` from `dhi_get_announcement`.
3. **Mind the coverage.** Announcements start in January 2025. Yearly figures (PATAMI,
   audit opinion, PN17 status) start from financial year 2025, so most companies have
   one or two years. If a question needs more years than exist, say so instead of
   estimating.
4. **Mind the cost.** Search, profile, announcement lists, announcement types and
   announcement details are free. Each page of `dhi_get_announcement_text` and each
   record from the yearly tools and director changes is charged to the user's DHI
   credit. Read a long document page by page only as far as the question needs.

## Choosing a tool

| You want to | Use |
|---|---|
| Find a company, or count companies matching a name | `dhi_search_company` (`count` is the total number of matches) |
| Its sector, market and financial year end | `dhi_get_company_profile` |
| Its announcements, newest first | `dhi_list_announcements` (narrow with `from_date`, `to_date`, `announcement_type`, `limit`) |
| The announcement type names to filter on | `dhi_list_announcement_types` |
| One announcement and its documents | `dhi_get_announcement` |
| A document's full text | `dhi_get_announcement_text`; while `next_block` is not null, call again with `start_block` set to it |
| Profit after tax and minority interest | `dhi_get_patami` (audited and unaudited figures, and the deviation) |
| Auditor and opinion, going-concern flags | `dhi_get_audit_opinion` |
| Whether it was a PN17 (financially distressed) company | `dhi_get_pn17_status` |
| Who joined or left the board | `dhi_get_director_changes` (already read out of the announcements, so prefer it to reading them) |

Dates are `YYYY-MM-DD`. The yearly tools take `years` (default 5); only years with data
are returned.

## Not available

Share prices, trading volumes, real-time market data, and financial, legal or
investment advice. Tell the user plainly when a question needs these.

## Errors

- **401:** the user is not signed in. Ask them to connect the `dhi-bursa` server and
  sign in with their DHI account.
- **402:** the account's credit is used up. Point them to
  https://my-mcp.dhi-ai.com/account to add credit.
- **429:** too many requests, or the account's daily or monthly record limit is
  reached. The message says when to try again.
- **A tool error** names the input to fix, for example an unknown company or a date
  out of range.

Documentation: https://my-mcp.dhi-ai.com/account/docs
