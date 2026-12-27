# The Chaser

Buyer mail, styles and tasks in one place, chased until they're done.

![The Chaser, showing every style by stage](screenshot.jpg)

The Chaser is a follow-up tracker for garment exporters. This is a working demo: download this folder and open `index.html` in any browser. There is nothing to install.

## What it does

- **Styles:**
  - *All:* every running style, its stage, and who it's waiting for. Pick a stage to narrow the list.
  - *Conflicts:* styles where the merchandiser's order sheet and the latest mail say different things, shown side by side.
  - *Not in sheet:* styles that appear in buyer mail but are missing from the order sheet.
- **Mail:** what each mail needs, with a reply ready to check. Mail is grouped by who it's waiting on: you, the team, the buyer or a third party such as a mill or test lab. Overdue is shown on top of that, whoever it's waiting on.
- **Tasks:** requests in mail become tasks on a Google Sheet, each with an owner, a due date and the proof that closes it. The owner gets a WhatsApp and an email when it's created, on the day it's due and each day it's overdue. Once it's overdue by 2 days it goes to the General Manager, and at 3 days to the Owner. Switch between the list and the sheet view. The Owner and General Manager can also download the sample sheet there.

## Who sees what

Use **Viewing as** to switch person:

- **Owner:** everything.
- **General Manager:** everything except the Owner's mail. The Owner's tasks can be seen but not changed.
- **Departments:** only their own department's tasks and mail, and the styles those involve.

This shows how the product would behave. The demo has no sign-in, so it isn't real access control.

## Try it

1. Open **Mail**, pick the first item and approve the reply.
2. Open **Tasks** and mark another task done.
3. Press **Run the 1:30 pm check**. The first task closes with proof. The second reopens, because there isn't any.

## Files

- `index.html`: the whole demo.
- `sample-sheet.xlsx`: the same sample data as a spreadsheet. Open it in Excel 2021 or later, or upload it to Google Drive and open it with Google Sheets.
- `screenshot.jpg`: the picture above.
- `.nojekyll`: tells GitHub Pages to serve the files as they are.

## About the demo

All buyers, orders, mails, people, suppliers, style numbers and figures are made up. The checks are simulated in the browser: nothing is connected to a mailbox, WhatsApp or a spreadsheet, and nothing is sent.
