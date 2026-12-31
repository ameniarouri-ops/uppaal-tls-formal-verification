# Formal Modelling of a TLS Handshake and Abstract Attack Scenarios with UPPAAL

[![Model XML validation](https://github.com/ameniarouri-ops/uppaal-tls-formal-verification/actions/workflows/xml-check.yml/badge.svg)](https://github.com/ameniarouri-ops/uppaal-tls-formal-verification/actions/workflows/xml-check.yml)

University project developed at the Faculty of Sciences of Tunis, Université Tunis El Manar.

This project uses UPPAAL timed automata to model a simplified TLS-style handshake and explore selected protocol and implementation weakness scenarios. It is an educational formal model, not an implementation or security assessment of a production TLS stack.

## Model contents

- Templates: `Client`, `Server`, `Attacker_POODLE`, `Attacker_Heartbleed`.
- Eight CTL queries covering properties such as deadlock freedom, session reachability, attack reachability and safety.
- UPPAAL-SMC probability analysis, as documented in the project report.
- Model variants before and after the selected countermeasures.

## Attack-scenario abstraction

The project includes abstract scenarios inspired by:
- **POODLE:** represented as a protocol-downgrade scenario.
- **Heartbleed:** represented as a heartbeat payload-length validation scenario.

These attacks are associated with older SSL/TLS implementations and protocol contexts. They are represented here as abstract scenarios around a simplified handshake; the model does **not** demonstrate that POODLE or Heartbleed attacks apply to TLS 1.3 itself.

## Countermeasures represented

- A minimum negotiated protocol-version guard for the downgrade scenario.
- A heartbeat payload-length check for the length-validation scenario.

The guards are abstractions used in the model. They are not substitutes for the corresponding protocol and implementation-level security mechanisms.

## Files

- `Rapport-TLS-UPPAAL.pdf` — full project report (French).
- `model_original.xml` — model before the countermeasures.
- `model_with_countermeasures.xml` — model with the countermeasure guards.

## How to inspect

Open either XML model in UPPAAL, inspect the templates and declarations, then run the queries documented in the report. Compare the original and countermeasure model results.

## Limitations

- Simplified timed-automata model; not a complete TLS specification.
- No real cryptographic operations, certificate validation or production network stack.
- No real man-in-the-middle implementation.
- Results apply only to the assumptions and properties encoded in these models.
- GitHub Actions checks that both model files are well-formed XML. This structural check does not execute UPPAAL or validate the semantics of the timed automata and CTL queries.

## Authors

Oussama Hkimi, Baraa Benarfi, Farah Benarbi, Rym Jlidi, Amani Arouri.
