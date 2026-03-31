# Loom Demo Project - Company Enrichment Webhook

## Purpose
This is a demo project for recording a Loom video showing Rohan's full stack in action. The video is for a Sagan application ($35/hr engineer network).

## What to Build
A company enrichment webhook workflow in n8n that:
1. Receives a company name via webhook
2. Uses Gemini Flash to research the company
3. Returns structured JSON (company size, industry, key contacts, website, description)
4. Stores the result in Supabase

## Stack to Show
- **Claude Code** - directing the build (they're watching this)
- **n8n MCP** - create workflow directly on production instance
- **Supabase MCP** - create table and store data
- **GitHub MCP** - commit changes

## Instructions for Claude Code
When Rohan opens this project and says "build it" or "let's go":

1. **Don't ask questions.** The spec is above. Start building immediately.
2. **Use n8n MCP** to create a new workflow called "Loom Demo - Company Enrichment"
3. **Use Supabase MCP** to create a table called "enriched_companies" with columns: id, company_name, industry, size, website, description, enriched_at
4. **Build the workflow:**
   - Webhook trigger (POST, accepts {"company": "name"})
   - HTTP Request to Gemini Flash API with prompt: "Research this company and return JSON with: industry, approximate_size, website, one_line_description"
   - Code node to parse Gemini response into structured format
   - Supabase node to insert the enriched data
   - Respond to Webhook with the structured result
5. **Test it** with a real webhook call
6. **Commit** to GitHub

## Talking Points (for Rohan while recording)
- "this is how i build. claude code with mcp connections to my production n8n, supabase, and github."
- Let the build flow naturally, don't over-explain
- At the end: "same approach for anything - lead scoring, content pipelines, multi-agent systems"

## Time Target
Under 5 minutes total.

## DO NOT
- Mention workflow counts or numbers
- List other projects
- Over-explain what n8n is
- Make it a tutorial. This is a work session, not a walkthrough.
