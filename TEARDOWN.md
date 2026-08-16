# Teardown checklist

Do not delete anything today. Read this, then run 1 week of real work through
the folders first. If the folders lose, keep what you had. I would rather you
beat me with evidence.

After that week, this is the order. It matters, because the order is what
stops you deleting something you actually need.

## Before you cancel a single thing

1. Write down what each tool is costing you per month. The real number, off
   the card statement, not the price on their homepage.
2. For each one, answer in a sentence: what would break tomorrow if this
   stopped tonight? If you cannot answer, that is your answer.
3. Export anything you cannot rebuild. Contacts, call recordings, invoices,
   client files. Put the exports in `ops/archive/` where you can still read
   them in 5 years.

## The order to cancel in

1. **The observability tool.** It exists to watch the other tools. When the
   other tools are gone it is watching an empty room. It goes first, and
   nothing depends on it.

2. **The vector database.** Check first whether anything is actually reading
   from it. Usually the answer is nothing has for months. Export whatever
   text went in, drop those files in the right folder, cancel it.

3. **The orchestration platform.** This is the expensive one and the scary
   one. Before it goes, list every job it runs on a schedule. Most of them
   are 1 of 3 things: a reminder, a copy-paste, or a report nobody opens.
   Rebuild the ones you still want as a line in Context.md and a folder.

4. **The extra agent seats.** You need 1. Cancel the rest.

5. **The course subscription, if it renews.** The money already spent is gone
   either way. The only question left is whether you keep paying rent on it.

## Do not cancel these

- Your email, calendar, phone, and payment processor. None of that is the
  swarm, all of it is the business.
- Your CRM, if real customer records live in it and nowhere else.
- Anything a client is actively logged into.
- Your backups. Especially not your backups.

## The last step

Put a note in `ops/archive/` with the date, what you cancelled, and what you
were paying. Write the total.

Then look at the total once a quarter. That number is the whole reason you
did this, and in 6 months you will not remember it unless it is in a file.
