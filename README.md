 Calabar House Finder

An AI-powered automated house-hunting and property matching platform built with n8n, Google Gemini, and Google Sheets for the Calabar Build with AI Hackathon.

Overview
House seekers in Calabar can submit their rental search preferences through an interactive n8n form, retrieve available listings from the `calabar_houses` Google Sheet, match and rank properties using an AI Agent powered by Gemini, pick from matching options on a follow-up form page, and verify live property availability before revealing owner contact details.

Workflow Architecture
1. Find a House (n8n Form Trigger): Captures user search criteria (preferred Calabar area, budget in NGN, property type, and preferences).
2. Get Available Houses (Google Sheets):** Fetches current property listings from `calabar_houses`.
3. AI Agent + Structured Output Parser (Gemini): Evaluates Calabar location proximity, budget fit (allowing up to 10% flexibility for strong location/type matches), property type, and user preferences—outputting ranked matches (`house_id`, `match_score`, `ai_reason`) in structured JSON while withholding landlord contact details until selection.
4. Match Houses to Search & Any Houses Found?: Formats matched listings for the selection step or routes to no Houses Found when no listings qualify.
5. Show Houses and Pick One (Next Form Page): Presents matched houses so the user can select one.
6. Reveal Owner Contact (Look Up Chosen House → House Still Available?):** Re-checks live availability in Google Sheets before displaying Show Owner Contact or House Not Available.

Key Guardrails & Features
- database-Grounded Matching: Uses only property records from `calabar_houses` without fabricating listings or prices.
- Privacy Protection:** Keeps landlord contact details hidden until a listing is chosen and verified as still available.
- Strict Fit Threshold: Returns an empty matches list rather than forcing poor matches when no properties fit.

 Submission Details
Project Name: Calabar House Finder (updated from Samtech OrderDesk AI (Delicious Gadgets))
Event: Calabar Build with AI Hackathon
Author: Onoja Samuel Edoka (Solo Entry)
