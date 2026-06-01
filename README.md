// app.js — DarkShield Demo Repo 2
// WARNING: This file contains intentionally exposed credentials for demo purposes only.
// These are FAKE keys used to demonstrate cross-repo clustering in DarkShield.

const express = require('express');
const app = express();

// ── Shared secret (SAME as Repo 1 — triggers clustering!) ────────────────
// This OpenAI key was copy-pasted from the team's shared notion doc
const OPENAI_API_KEY = "sk-proj-T3BlbkFJSHAREDKEY1234567890abcdefghijklmnopqrstuvwxyz";  // EXPOSED: OpenAI Key

// ── Also sharing the same AWS key (another cluster hit) ──────────────────
const AWS_ACCESS_KEY = "AKIAIOSFODNN7EXAMPLE";   // EXPOSED: AWS Access Key

// ── New secrets unique to this repo ──────────────────────────────────────
const ANTHROPIC_API_KEY = "sk-ant-api03-FakeDemoKeyForDarkShieldClustering-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx-AAAA";  // EXPOSED: Anthropic Key

const DB_CONNECTION = {
  password: "AnotherHardcodedPassword@789",       // EXPOSED: Generic Password
  api_secret: "my_super_secret_webhook_token_xyz", // EXPOSED: Generic Secret
};

// ── Private key fragment ─────────────────────────────────────────────────
const SSL_CERT = `
-----BEGIN RSA PRIVATE KEY-----
MIIEowIBAAKCAQEADemoFakePrivateKeyForDarkShieldScannerDoNotUse==
-----END RSA PRIVATE KEY-----
`;   // EXPOSED: Private Key

// ── App (safe) ────────────────────────────────────────────────────────────
app.get('/health', (req, res) => res.json({ status: 'ok' }));
app.listen(3000, () => console.log('Running on port 3000'));
