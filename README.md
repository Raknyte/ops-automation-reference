# Operations Automation: How the Tools Work

Write-ups of Google Apps Script tools I designed while running operations for a food delivery platform. Each one explains the problem, how the tool works and what changed. Company names, file IDs and internal terms have been taken out.

I designed the tools and built them with AI coding assistants. The design, the rules and the troubleshooting were mine.

The code itself is not published here.

## What's here

| Area | Tool | Result |
| --- | --- | --- |
| Incentive payouts | Incentive master file: payout calculator and pay cycle consolidator | Fortnightly checks for thousands of riders cut from about 6 hours of work to about 5 minutes |
| Coverage mapping | SPADE delivery coverage mapper (SPADE+ beta) | A chain of more than 150 outlets mapped in under 10 minutes, instead of about 10 minutes per outlet |
| Looker links | Prefilled Looker links from Google Sheets | About an hour saved on each fortnightly incentive run |
| Shift roster | Rules-based shift roster | Fair, audited rosters for any period, and an end to complaints about unfair shifts |
| Mail merge | Compliance mail merge | No more send limits, and no risk of the wrong notice going to a rider |

## Automated rider incentive payouts

An associate used to spend about 6 hours of work, spread over two business days, downloading reports and changing filters for every fortnightly pay run, and each incentive scheme was handled separately. I tested the approach on one small fixed incentive first. Once that worked, I built a master file that brings every scheme under one roof. Every run starts from it, so there is one audit trail.

- Campaigns are set up as rules, not code: fixed payout, per order or streak bonus, with acceptance rate conditions, vehicle filters, order ranges, target rider lists and a spending cap. After launch the associate only typed in each campaign's rules.
- Two weeks of order data crashed a single sheet, so the master file saves a daily snapshot to a shared drive, one file per pay cycle, and clears old snapshots after six months.
- When a rider used more than one vehicle in a day, the calculator pays at the rate for the fastest one, because vehicle changes went through a slow admin process the rider could not control. The CPF deduction still uses the slowest vehicle, in line with CPF rules.
- For streak incentives, a rejected and an accepted order logged in the same second are ordered by a fixed rule that gives the rider the benefit of the doubt, and every such case is logged.
- The pay cycle consolidator works out each payout less the Fixed Expense Deduction Rate (FEDR) by vehicle type for platform worker CPF, builds an executive summary and emails an alert when a vehicle type is missing or unknown.
- A test run found the old manual check was using an older campaign's filters. It was fixed before any rider was paid.

## Delivery coverage mapping (SPADE and SPADE+)

The strategy team mapped delivery coverage one restaurant at a time, overlaying each by hand, at about 10 minutes per restaurant. I built SPADE so the commercial team could do it themselves. It went live in December 2025 and was rolled out across a commercial team of about 50, including account managers, business development and sales development. It mapped every outlet of a chain with more than 150 outlets in under 10 minutes, and showed coverage for a new retail partner we had no coverage data for.

The team used it to pitch wider coverage into areas with none, to limit overlapping coverage between nearby outlets so a busy outlet was not overloaded, and to show partners their own coverage.

- Each user works in their own copy, but all the logic sits in one master script, so a fix reaches every copy without anyone re-copying a file. The daily sync runs only from the master file.
- Looks up each outlet by ID in a central store, or by postal code when the ID is missing, and exports map layers that open in Google Maps.

SPADE+ added extended coverage and revenue tiers by travel time. It was still in beta when my work there ended and was not released.

## Prefilled Looker links

Every pay run meant opening several Looks and changing the same filters by hand. A Look's filters can be set in its link, so I built Google Sheets formulas that write the link from cells in the sheet. Choosing the vehicle type, delivery zone and pay period from drop-downs opens the report already filtered. A bonus for motorbikes delivering into one zone became a bonus for bicycles in another zone just by changing two drop-downs. This took about an hour off each fortnightly incentive run.

I later used the same method on dashboards, starting with the work injury claims dashboard, and set up Looker feeds into Google Sheets so one sheet could pull from several reports.

## Rules-based shift roster

Network monitoring shifts were first allocated at random, with no regard for leave, holidays or workload. People swapped out of hard shifts, and colleagues who covered without a swap back built up days off in lieu, then took them during busy periods. I rebuilt the roster around rules.

- Skips anyone with an out-of-office entry in Google Calendar, and treats public holidays and weekend sessions separately.
- No back-to-back shifts, and a weekly limit for each person.
- Month-to-date and year-to-date counts for each person, so the next shift goes to whoever has done the fewest.
- Every swap and cover is logged, which kept days off in lieu close across the team.
- Builds a roster for any period, where the old version only went a month ahead.

After it went live there were no more complaints about unfair shifts.

## Rider compliance mail merge

A free mail merge tool capped how many notices we could send and could not schedule, and picking the template by hand risked sending a rider the wrong notice. This replaced it inside Google Sheets.

- Five notice types, each with its own HTML template.
- Only one authorised account can send.
- Checks every pending row first and sends nothing if an email address is blank.
- Spaces out batches of more than 20 emails to avoid spam filters, and records the send time or the error against each row.
- Tested with 999 emails sent in batches before it went live.

## About this repository

This repository describes the tools. It does not hold their code. I'm happy to walk through how any of them works in a conversation.

Built by AJ Sirajudeen. [LinkedIn](https://www.linkedin.com/in/ajsiraj)
