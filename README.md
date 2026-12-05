# Custom Nuclei Templates

Repositório de templates customizados para o Nuclei, focado em exposições, misconfigurations, CVEs recentes e detecções úteis para threat intelligence e reconhecimento ofensivo/defensivo.

## Estrutura

```
http/
├── cves/2026/           # Templates de CVEs (organizados por ano)
├── exposures/          # Arquivos sensíveis expostos (.git, .env, etc)
└── misconfiguration/   # Configurações inseguras
workflows/              # Workflows de templates
```

## Uso

```bash
# Scan com todos os templates locais
nuclei -t http/ -u https://target.com

# Apenas exposures
nuclei -t http/exposures/ -u https://target.com

# Apenas CVEs
nuclei -t http/cves/ -u https://target.com

# Com tags
nuclei -tags cve,exposure,git -u https://target.com

# Lista de alvos
nuclei -t http/ -l targets.txt
```

## Templates incluídos

### Exposures / Misconfiguration
- `http/exposures/exposed-git-config.yaml` — Detecta `.git/config` exposto
- `http/exposures/exposed-env-file.yaml` — Detecta arquivos `.env` expostos
- `http/misconfiguration/directory-listing.yaml` — Detecta directory listing

### CVEs (2026) — Classificação de qualidade

| CVE | Classificação | Notas |
|-----|---------------|-------|
| CVE-2026-133968 | FULL_VALIDATION | Traversal write + read-back PoC com marker |
| CVE-2026-106125 | FULL_VALIDATION | Unauth RCE via md5 callback (hash conhecido) |
| CVE-2026-126752 | FULL_VALIDATION | Unauth RCE via DAG API + interactsh |
| CVE-2026-126755 | FULL_VALIDATION | (conforme revisão anterior) |
| CVE-2026-144233 | PARTIAL_POC | Tenta mintar JWT via OAuth2 proxy e valida access_token |
| CVE-2026-145025 | PARTIAL_POC | Password reset poisoning — verifica aceite do payload |
| CVE-2026-133469 | PARTIAL_POC | Auth bypass via cookie authenticationToken=j:{} |
| CVE-2026-61500 | PARTIAL_POC | HFS PRNG leak indicators |
| CVE-2026-59310 | PARTIAL_POC | vCenter fingerprint + syslog probe |
| CVE-2026-133323 | PARTIAL_POC | Version + AWV exposure |
| CVE-2026-123903 | VERSION_FINGERPRINT | vCenter /sdk build extraction |
| CVE-2026-0322 | VERSION_FINGERPRINT | PAN-OS management fingerprint |
| CVE-2026-118207 | VERSION_FINGERPRINT | Exchange version/build |
| CVE-2026-126259 | VERSION_FINGERPRINT | FortiOS version range |
| CVE-2026-76466 | VERSION_FINGERPRINT | Expressway version |
| CVE-2026-126253 | EXPOSURE_ONLY | Apenas detecta login FortiGate — issue aberta para reescrita |
| Demais | VERSION_FINGERPRINT | Revisar individualmente conforme necessidade |

**Legenda**
- **FULL_VALIDATION**: Confirma a vulnerabilidade com evidência forte (ex: marker write/read, OOB, hash conhecido).
- **PARTIAL_POC**: Verifica comportamento anômalo ou leak sem impacto destrutivo.
- **VERSION_FINGERPRINT**: Detecta produto + versão potencialmente vulnerável.
- **EXPOSURE_ONLY**: Apenas presença do produto/endpoint, sem indicação de vulnerabilidade.

## Adicionar novos templates

1. Crie o arquivo YAML no diretório apropriado (`http/cves/YYYY/` para CVEs)
2. Siga o padrão de `id`, `info` e matchers específicos
3. Prefira validação real (PoC) sobre fingerprint puro quando possível
4. Teste localmente: `nuclei -t seu-template.yaml -u https://testphp.vulnweb.com`
5. Marque `metadata.verified: true` somente após teste bem-sucedido

## Referências

- [Documentação oficial Nuclei](https://docs.projectdiscovery.io/templates/introduction)
- [Template Creation Guide](https://github.com/projectdiscovery/nuclei-templates/blob/main/TEMPLATE-CREATION-GUIDE.md)
