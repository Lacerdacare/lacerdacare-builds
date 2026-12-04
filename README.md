# LacerdaCare

Public map of a private clinic-supply platform. The shop is live at [www.lacerdacare.com](https://www.lacerdacare.com). The apps behind it take a clinic order the way the clinic already writes it, on chat, and turn that chat into a checked cart and an open Shopify draft.

Built by Anil Lacerda in Goa. GitHub: [github.com/Lacerdacare](https://github.com/Lacerdacare).

This repository is a description. Production source stays in private repositories, because those repos hold clinic orders, shop credentials, and payment integrations.

## What a reviewer can open

| | |
|---|---|
| This page | [github.com/Lacerdacare/lacerdacare-builds](https://github.com/Lacerdacare/lacerdacare-builds) |
| Live shop | [www.lacerdacare.com](https://www.lacerdacare.com) |
| Profile | [github.com/Lacerdacare](https://github.com/Lacerdacare) |

Paste this if the form has a short text box as well as a link:

> I run LacerdaCare, a clinic-supply shop in Goa ([lacerdacare.com](https://www.lacerdacare.com)). The public write-up is [github.com/Lacerdacare/lacerdacare-builds](https://github.com/Lacerdacare/lacerdacare-builds). Production repos are private. The main build is cart-as-chat: a customer Flutter app and a staff Flutter app on a FastAPI backend, plus an overdue desk and a telemarketing desk on the same Shopify store. Grok is the fallback matcher when a pasted WhatsApp order is ambiguous, and a person still confirms the draft.

## The product

Dental clinics in Goa order in a few lines: a name, a quantity, a product shorthand, and a delivery day. LacerdaCare keeps the public catalogue on Shopify and runs the daily work in five private systems.

```mermaid
flowchart LR
  clinic[Customer app]
  staff[Staff app]
  api[FastAPI backend]
  shop[Shopify]
  chat[Firestore chat]
  overdue[Overdue desk]
  calls[Telemarketing desk]

  clinic --> api
  staff --> api
  clinic --> chat
  staff --> chat
  api --> shop
  api --> chat
  overdue --> shop
  calls --> shop
```

## Cart as chat

The conversation is the cart. It is called a communication loop: one thread for one episode of ordering.

A clinic types the way they would on WhatsApp. A plus button inserts a live product card from the Shopify catalogue: photo, variant, quantity, remark, line price. The same cards sit in a cart section under the thread. Changing a quantity, a remark, or removing a line writes a new note into the transcript. Older messages stay as they were, so the thread is the history of the cart.

There is one active loop per clinic. Closed loops stay in the list and can be reopened. On reopen, the cart shows the last approved snapshot.

The customer presses **Approve your cart**. That stores the snapshot on the server and unlocks one button in the staff app: **Make Draft Order**. Until that approval, the button stays off. Staff can still help before approval. They search the same catalogue, add a product into the customer's thread, and correct quantity or remarks. The customer sees the staff-added card in the same loop and can edit it.

The draft that follows is one open Shopify draft for that customer. It carries the approved lines and a note from the transcript. Creating the draft does not email an invoice. A person decides that later.

A clinic can also submit a structured cart, with remarks on each line, when they want a form instead of a thread. Both paths land in the same staff inbox.

Lines that need a prescription or a drug-licence check stay with a person. Chat is attached to a Shopify order only when staff choose that order and the messages to attach. The customer app cannot attach chat to an order by itself.

## Backend

FastAPI service used by both Flutter apps. It is the only app that talks to Shopify Admin.

- Customers sign in with the phone number already stored on their Shopify customer. The backend resolves that phone to the shop account and returns profile and balance due.
- Balance due is read from Shopify's outstanding total, including after edits, partial payments, and credits.
- Staff sign in with their own API key. The Flutter apps do not hold the Shopify token.
- Chat is stored so both apps can show it live. Firestore carries the thread. The backend remains the source for cart approval and draft creation.
- A routing graph runs compliance, credit, and a proposed path, then a critic. Execution waits until a person approves. The graph does not place the order on its own.
- Staff can paste a clinic WhatsApp message. Fixed rules match the doctor and the usual product. Grok is called only when those rules cannot choose. The model does not receive the shop token. Staff still press Create. An unclear doctor, an unclear size, a regulated item, or a duplicate open draft always waits for that person. The draft stays open and uninvoiced.

Hosted for the shop team. A production dry run in July 2026 went through chat, cart, customer approval, and a real Shopify draft.

## Customer app

Flutter app for the clinic. iOS, Android, and macOS.

Home shows who is signed in, what is due, a chat box, and recent products from that clinic's own orders. Messages and the cart update while the app is open. The app calls only the LacerdaCare backend. It does not call Shopify.

Phone sign-in for clinics outside the pilot is the remaining rollout. The pilot path already uses the hosted backend.

## Staff app

Flutter app for the counter. Mac, Windows, Android, and iOS. Each person has their own key, stored on that computer after the first login.

The inbox is the clinic's chat. Staff reply, add to the customer's cart, and create the Shopify draft after approval. A new message chimes while the app is open. Staff can start a fresh loop for a clinic.

Two more doors sit on the same inbox:

- **WhatsApp order.** Paste the clinic's message, check the proposed doctor and lines, then create one open draft. The Windows shop PCs only paste and confirm. Matching and the model call stay on the server.
- **Procurement.** The same app opens the supplier purchase-order ledger. Customer drafts and supplier purchase orders are different objects and stay in different services.

## Overdue desk

Django app, separate from the chat backend and from telemarketing. It reads fulfilled Shopify orders that are still unpaid. Due date comes from the payment schedule when Shopify has one, otherwise from the order date plus the shop's credit days. Unfulfilled orders are left out.

The day's work is a set of clinic cards: name, place, amount, the orders, and a WhatsApp reminder ready to copy. Staff mark a card prepared or sent. Generating the same day again rebuilds the cards from Shopify. The last reminder date is kept, so a later day still knows the clinic was already reminded. Removing a card removes it from the desk only. The Shopify customer stays.

A person sends the WhatsApp message. A voice agent that would call these clinics is specified and is not dialing anyone.

## Telemarketing desk

Django app on the same Shopify customers, with its own database and its own login. It is not the overdue desk and it is not the staff Flutter app.

Once a day it builds a short call list: clinics with a phone, no recent order, and no recent completed call. The list is a fixed size and is not rebuilt if today's list already exists. Call history is read from this app's own table. Staff mark answered, no answer, or walk-in, and they write a note before the call can be closed. Successful shop lookups used while building the list are cached. A read-only sales assistant can ask for today's list, the notes, and a customer summary. It cannot create a draft or open a supplier bill.

## How Grok is used

Grok Build, on the shop Mac, is how these systems are designed and changed: the apps, the Shopify catalogue work, the WhatsApp order checker, and the written spec for overdue calls.

In production there is one model call. Pasted WhatsApp orders are matched by rules first. Grok runs when the rules cannot choose a doctor or a product. Staff still confirm. The shop token stays on the server.

The overdue voice agent is a later build. The desk already decides who is due. The agent would speak. A person would handle exceptions. That switch is off.

## Stack

| Piece | Built with |
|---|---|
| Backend | Python, FastAPI, Shopify Admin GraphQL, Firestore, LangGraph |
| Customer and staff apps | Flutter, Firebase Auth and Firestore |
| Overdue desk | Django, PostgreSQL, Shopify Admin GraphQL |
| Telemarketing desk | Django, Django REST framework, PostgreSQL |
| Shop | Shopify, [www.lacerdacare.com](https://www.lacerdacare.com) |
| Hosting | Render for the Python services. The Flutter apps are installed on the shop Macs, Windows counters, and phones. |

## What stays private

The backend, both Flutter apps, the overdue desk, the telemarketing desk, and the purchase-order ledger are private GitHub repositories under [Lacerdacare](https://github.com/Lacerdacare). This page does not include source, customer records, staff keys, or payment material.

A simplified picture of the cart gate:

```text
clinic edits product cards inside one chat loop
  -> every edit is appended as a note
  -> clinic presses Approve
  -> server stores the approved snapshot
  -> staff draft button turns on
  -> staff create one open Shopify draft
  -> invoice stays a separate human decision
```

## Status

The shop is live. The cart-to-draft path has been run against the hosted backend and has created a real Shopify draft. The overdue desk and the telemarketing desk run as separate staff tools on that same store. Wider clinic phone sign-in, and any automated overdue call, are still ahead.
