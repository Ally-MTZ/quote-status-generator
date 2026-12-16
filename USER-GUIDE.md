# Quotation and Status Update Generator: how to use it

**What it does:** You paste a customer's email and get a standard reply ready to paste into Outlook. It handles three kinds of reply: a quotation, a shipment status update, or an acknowledgement. The app never sends anything itself.

## First time only (2 minutes, each team member)
1. Open the app link on your phone or PC.
2. It opens on **Settings**, which starts empty. Enter your name as you sign emails. Add your mobile and extension if you want them in the signature.
3. Load the company details: paste the company settings text that your team lead shares into **Back up or share settings**, then tap **Load pasted backup**. This fills in the company name and address, phone lines, enquiry contacts and quotation reminder. Your own name is kept. You can also type them in yourself.
4. That's it. Your settings are saved on that device only.

## Every time an email comes in
1. In Outlook, copy the customer's email. Include the "From:" line if you can.
2. In the app, pick the tab: **Quotation**, **Status update** or **Acknowledgement**.
3. Paste the email and tap **Read email**.
4. Check the fields. Each one is tagged:
   - **Found**: read from the email.
   - **Check**: guessed, for example a name taken from the email address or the default origin KUL.
   - **Not in email**: you must fill it in.
5. Read the list above the draft:
   - **Fix first** (red): the draft can't be copied until you fix it.
   - **Check** (yellow): confirm it, for example possible dangerous goods or a rate card with no expiry date.
6. Read the draft. Tick **"I have checked…"** and tap **Copy email body**.
7. In Outlook, press **Reply**, paste, look once more, then press **Send** yourself.

## Quotation tab
**Basic information (all required except the description):**
- Origin and destination
- Commodity: General Cargo (GCR), Perishable, Dangerous Goods or MDP
- Special handling: None, Non-stackable, DIP, VUN or EXPRESS
- Number of pieces
- Weight: total weight or weight per piece
- Dimensions

The app works out chargeable weight (L × W × H cm ÷ 6000, compared with gross weight, rounded up to 0.5 kg) and shows the sum.

**Fastest way: rate cards on hand (automatic).**
Once rate cards are uploaded (see "Uploading rate cards" below), the app fills in the rates automatically as soon as origin, destination and commodity are entered. It quotes every card that:
- matches the route and commodity
- is in date (Valid from / Valid until)
- is in your quote currency
- has a weight break or minimum that covers the chargeable weight

The cheapest goes first. The blue box at the top of section 4 lists which cards were used and why the others were left out, for example expired, a different commodity, or no rate for the weight. If you change an auto-filled option (say, the markup), it won't be overwritten. Tap **Quote from rate cards on hand** to refresh it.

**Second way: paste a rate you just received.**
1. Copy the rate from the airline's or GSA's email. It can cover one airline or several.
2. Paste it into **"Paste the airline's buy rate here"** and tap **Fill rates from paste**.
3. Each airline becomes an option, filled with its weight breaks, other charges, routing, schedule and notes. The markup is added automatically.

It reads lines like these:
- `EK / KUL-DXB (GCR)` or `HY KUL-DXB (GCR)`: starts a new airline
- `+100KG: RM3.55 /KG` or `+1000.0K onwards – RM 12.90/KG`: a weight break (the words "ALL IN" are kept)
- `FSC – RM 3.65/C.WT (note)`, `AWB: RM5.00` or `SCC : MYR 150.00 / SHPT`: other charges
- Tiered fees such as `CG Fee:` with lines under it
- `Routing:`, `Schedule:` (including multi-line schedules) and `**` / `Subject to…` notes

**Always check after pasting:**
- **Amber box in an option:** lines the app didn't understand. They are left out of the email, so add them by hand if they matter.
- **Airline notes:** they go into the email. Delete anything meant only for us.
- **Rate in another currency** (for example USD): copying is blocked until you convert it.
- **Rate for another route or commodity:** you get a warning.
- **Buy rate in the notes or schedule:** copying is blocked.

**Or enter rates by hand, one block per airline option:**
1. Enter the carrier's 2-letter code and the routing, for example `KUL-LHR-ORD`.
2. Check the **airfreight markup per kg**. It defaults to 0.30 and you can change the default in Settings. It applies to weight-break rates only. Other charges are passed on at cost unless you type a markup on that charge.
3. For each weight break, enter **From (kg)** and the **buy rate**. The sell rate (buy + markup) appears automatically.
4. Optional: add a minimum charge, with its own markup.
5. Use **Add charge** for any other charge, such as FSC, MYC, AWB or DG Fee. Enter its buy amount, a markup (0 to pass it on at cost), what it is charged per (/KG, /C.WT, /AWB, /MAWB, /HAWB, /SHPT or flat), and an optional note such as `01 DEC-15 DEC`.
6. Add the schedule (one line per sector) and any notes for the customer.

**What the customer sees:** only sell rates. **Buy rates and margin never go into the email.** The green box under each option shows which weight break applies and the estimated margin, for you only.

**Reusing rates:**
- **Save for reuse** turns an option into a rate card (section 5).
- **Duplicate** copies an option, so you can quote a second airline quickly.

## Uploading rate cards (section 5)
1. Tap **Copy Excel template**, then paste it into cell A1 of a new Excel sheet.
2. Fill in one row per airline, route and commodity. Use **buy rates only**.
   - Columns: Carrier, Origin, Destination, Commodity, Routing, Currency, Min, +45, +100, +300, +500, +1000, All in, Other charges, Schedule, Valid from, Valid until, Notes for customer.
   - You can add or remove "+kg" break columns.
   - Other charges go in one cell, separated by `;`, for example `FSC 3.65 /C.WT; AWB 5.00; MYC 1.15 /KG (01 DEC-15 DEC)`.
   - Schedule lines are separated by `|`.
   - Dates are day/month/year.
   - Rows containing "Example row" are ignored.
3. Upload the file (.xlsx, .csv, or a .txt in the paste format). You can upload several files at once.
4. Read the message under the buttons. Rows it couldn't use are listed with the row number and the reason, for example a missing code, a rate that isn't a number, an unknown commodity or an unreadable date. They are never guessed.

A newer upload replaces cards with the same airline, route, commodity and "valid from" date. **Delete expired cards** clears old ones.

**Keeping the team in sync:** rate cards are saved on each phone or PC. The simplest routine:
- One person, for example pricing or Finance, keeps **one master Excel rate file** on SharePoint or Teams.
- When it changes, they tell the team.
- Each agent uploads the latest file.

Settings → Copy backup also still works for passing everything on in one go.

**The draft stays locked if:**
- any required field is empty
- the carrier code is not 2 letters
- a weight break or charge row is half filled
- the rate has passed its "valid until" date
- the example figures are still in place

## Status update tab
- The AWB number is checked against its check digit, so a typo is caught before the customer sees it.
- Each status asks only for what it needs. For example, **Delayed / offloaded** requires a reason and the new flight, so nothing is guessed.

## What it will not do
- It doesn't read your Outlook inbox or send email. You copy and paste.
- It doesn't look up rates or track flights. It uses the rate cards you keep and the status you enter.
