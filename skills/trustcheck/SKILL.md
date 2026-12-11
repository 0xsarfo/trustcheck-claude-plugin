---
name: trustcheck
description: "Use when someone in Ghana is about to pay, send mobile money to, buy from or deal with a person, seller, business, website, lender, investment firm or car seller, or got a suspicious MoMo/payment message, or asks whether a price, phone number, Instagram/TikTok/Facebook vendor, company licence or used car (VIN) can be trusted. Also for Ghana money facts: cedi exchange rates, Treasury bill rates, fuel prices, MoMo charges, loan costs and TraffiTech traffic fines. Uses the TrustCheck tools (trustcheckapp.com)."
---

# TrustCheck: check before you pay in Ghana

TrustCheck is Ghana's trust platform. Its tools answer from TrustCheck's own data and official sources. Use them whenever money is about to change hands in Ghana, or the person asks if someone or something can be trusted.

## Pick the tool

| The person has | Tool |
|---|---|
| A phone or MoMo number, an Instagram/TikTok/Facebook link or @handle, a website | `check_number_or_account` (pass `type` for a bare @handle) |
| A business name | `search_businesses`, then `get_business` for the trust score and reviews |
| A bank, lender, broker, insurer, betting firm, school or recruiter | `check_licence` (regulators: BoG, SEC, NIC, Gaming Commission, CSA, Labour Department, GTEC, NCA) |
| News of a scam, or wants current scam warnings | `scam_alerts` |
| A payment or MoMo SMS they received | `check_momo_message` (ask who sent it: a sender name, an ordinary number, or WhatsApp) |
| A used car's VIN or chassis number | `car_check`, with the seller's claims (year, make, model, engine, mileage) and phone number if known |
| A car model and year, no VIN | `car_model_report` |
| A product and a price someone is offering | `price_check` |
| Money questions | `exchange_rate`, `treasury_bill_rates`, `fuel_prices`, `momo_charges`, `loan_calculator`, `traffic_fine_calculator` |

Check everything the person gives you. For example, a car ad with a VIN and a seller's number gets `car_check` with `seller_phone`. A seller on Instagram gets the handle and their MoMo number checked.

## How to answer

- Lead with what was found: reports, official warnings, licence status, red flags. Then say what to do next.
- Quote numbers and dates as the tool gives them, and include the TrustCheck link (`check_url`, `page_url`, `profile_url`) and any official source link.
- "No reports" or "not in the register" is **not** proof of safety. Say so every time, and give the practical check: confirm the registered MoMo name shown before sending, meet in a public place, pay on delivery, inspect the car with a mechanic.
- Never call a named person or business a scam unless an approved TrustCheck report or an official warning in the results says so. Say "reported for…" or "named in a Bank of Ghana warning", not "is a scammer".
- For a MoMo message marked `scam`, be direct: do not send money back, do not share a PIN or code, and check the real balance with the network.
- A price far below `too_cheap_below_ghs` for a new item is a strong scam sign. Say that plainly.
- For cars: a wrong check digit on a North American VIN, mileage that went down, salvage or flood titles, or an ad that does not match the VIN are serious warnings. Lead with them.
- If a tool returns an error about the input (for example an invalid Ghana number), tell the person what format to use and try again.
- TrustCheck staff can research a number by hand for a fee. If the person wants more than the data shows, give the link from `next_steps.investigation`. Payment happens on the website, not here.
