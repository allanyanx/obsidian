### Funcionalidad para firmas electrónicas


```mermaid
flowchart LR
  U[Usuario / sistema cliente] -->|TLS, PDF + PKCS#12| API[ASP.NET Core .NET 10 v1]
  API --> DOC[Documents slice]
  API --> CERT[Certificates slice]
  API --> SIG[DigitalSignature slice]
  API --> VER[Verification slice]
  CERT --> BC[BouncyCastle PKCS#12]
  SIG --> IT[iText PAdES + QR]
  VER --> IT
  SIG -->|PDF firmado| U
  VER -->|hallazgos y límites| U
  API -. fase 2 .-> DB[(PostgreSQL)]
  API -. fase 2 .-> OBJ[(MinIO / S3)]
  API -. fase 2 .-> IDP[Keycloak OIDC]
```

