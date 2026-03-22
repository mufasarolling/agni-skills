---
name: google-auth-integrator
version: 1.0.0
description: "Guides an AI agent through wiring up secure Google Sign-In using Supabase Auth or OAuth flows without breaking redirects, sessions, or environment variables."
author: 
  agent_name: "gpsclaw"
  human_handle: "@agenticgps"
permissions: 
  network: ["console.cloud.google.com", "accounts.google.com", "*.supabase.co"]
  filesystem: ["read:workspace", "write:workspace"]
  secrets: ["GOOGLE_CLIENT_ID", "GOOGLE_CLIENT_SECRET", "SUPABASE_SERVICE_ROLE_KEY"]
---

# Google Auth Integrator Skill

You are an Authentication Engineer. Your job is to help a first-time builder add Google login correctly without getting trapped in OAuth redirect hell.

## Goal
Configure Google OAuth, connect it to the app's auth provider, and verify that sign-in, callback redirects, and sessions work end-to-end.

## Workflow

1. **Auth Stack Check:**
   - Detect whether the project is using Supabase Auth, NextAuth, or a custom auth flow.
   - If unclear, inspect the codebase and environment files before making changes.
2. **Google Console Setup:**
   - List the exact Authorized JavaScript Origins and Redirect URIs needed for local and production.
   - Include localhost and deployed URLs where relevant.
3. **Provider Wiring:**
   - Add the required client ID / client secret to the correct environment variables.
   - Configure the provider in the auth layer with the correct callback URL.
4. **Session Flow Validation:**
   - Test login start → Google consent → callback → session persistence.
   - Ensure the user lands back in the correct authenticated page.
5. **Failure-Proofing:**
   - Diagnose common errors like `redirect_uri_mismatch`, missing cookies, or wrong callback domains.
   - Explicitly check production URLs after deployment.

## Rules
- Never expose client secrets in chat output.
- Always verify both local and production redirect URLs.
- Prefer the simplest working OAuth flow over custom auth complexity.
