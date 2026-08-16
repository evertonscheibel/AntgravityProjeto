# Security policy

Do not report vulnerabilities in public issues. Contact the repository owner privately with reproduction steps and potential impact.

Secrets, production data, database dumps and real credentials must never be committed. Use `.env.example` only as a documented template and rotate any credential that is accidentally exposed.

Production databases must restrict network access to explicitly authorized sources. Review dependencies and authentication controls before every release.
