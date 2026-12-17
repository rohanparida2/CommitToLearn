# FOSS Ecosystem: Security and Community

## Community roles
- **Maintainers:** review, merge and set direction
- **Contributors:** code, docs, design, testing, translation
- **Users:** report bugs and give feedback

## Organisations
Linux Foundation, Apache Software Foundation, Free Software Foundation, Open Source Initiative

## Security
Open code can be audited by anyone, but that does not guarantee anyone has done it.

| Incident | Lesson |
|---|---|
| Heartbleed (OpenSSL, 2014) | Critical projects need funding and review |
| Log4Shell (Log4j, 2021) | Know your dependencies |
| XZ Utils backdoor (2024) | Supply chain attacks can target maintainer trust |

## Best practices
- Update dependencies regularly
- Use scanners such as Dependabot
- Keep an SBOM (Software Bill of Materials)
- Report vulnerabilities privately, following `SECURITY.md`