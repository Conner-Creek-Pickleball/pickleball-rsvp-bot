# Pickleball RSVP Bot Project – Conversation Summary

**Date:** August 5, 2026  
**Status:** Planning / Ready to bootstrap

## Project Goal
Create a low-noise RSVP system for pickleball (or similar) group gatherings that works primarily over SMS/MMS without flooding the group chat with every response. Supports Yes/No/Maybe + notes, min/max players, and firm/flexible time frames.

## Core Architecture (Option A – Recommended)
- **Primary:** SMS/MMS bot phone number that listens in the group or receives 1:1 texts
- **Quiet responses:** People reply to the bot or use a shared web form
- **Source of truth:** Supabase (free tier preferred) or Airtable
- **SMS Provider:** Telnyx (lower cost) preferred over Twilio
- **Parallel option:** Simple web form for quieter RSVPs
- **Future:** Optional Telegram bot, multi-group support

## Key Features Decided
- Yes / No / Maybe with optional notes
- Min / Max players tracking and announcements
- Firm vs Flexible time preference
- Live tallies and status summaries (posted only when useful)
- Users can create and manage **multiple groups**
- Sponsorship display + donation links
- Scalable to larger groups via shared database + web form

## Cost Estimates (Telnyx + Supabase)
- Typical single group: **$80–250 per year** (most land in $100–180)
- Phone number ~$12/year
- SMS volume is the main variable cost
- Supabase free tier is sufficient for a long time
- Multi-group version spreads fixed costs → much lower cost per group

## Twilio vs Telnyx
- **Telnyx**: ~50% cheaper per message, good throughput → preferred for cost
- **Twilio**: Better low-code tools (Studio) and documentation → easier if avoiding code

## Bootstrap Path
1. Web form only (zero SMS cost) using Supabase or Airtable
2. Add Telnyx number + simple webhook
3. Add donation/sponsor section
4. Later add multi-group dashboard so users can create/manage multiple groups

## Sponsorship & Donations
- Easy to add donation links (Stripe, PayPal, Ko-fi, etc.) and sponsor branding
- Strong potential for a company to sponsor a multi-group version, making the tool free or near-free for many groups
- Users can create and manage their own groups via a simple dashboard

## Next Steps
- [ ] Set up Supabase project and tables (groups, events, responses, sponsors)
- [ ] Create simple web form
- [ ] Get Telnyx number + complete 10DLC registration
- [ ] Write webhook handler for Yes/No/Maybe parsing
- [ ] Add donation + sponsor display
- [ ] (Later) Multi-group user dashboard

## Conversation Topics Covered
- Feasibility of SMS bot in group chats
- Notification control and quiet RSVPs
- Scalability
- Cost comparison and free/near-free options
- Multi-group architecture
- Sponsorship models

---
*Auto-generated from planning conversation with Grok on August 5, 2026.*