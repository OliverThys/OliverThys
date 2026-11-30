# Oliver Thys

Développeur full stack et IA à Mons (Belgique), co-fondateur de [Maolys](https://www.maolys.com).
Ouvert au mi-temps, au temps plein et aux missions freelance.

## HelloJADE

Je suis le seul développeur de HelloJADE. Jade, une assistante vocale, appelle les patients après leur sortie de l'hôpital, leur pose un questionnaire médical et indique aux soignants qui rappeler. En production au CHR EpiCURA depuis mai 2025.

- Téléphonie pilotée par le code : Asterisk (ARI) commandé par FastAPI, Celery et Redis, relié à l'Avaya de l'hôpital en SIP/TLS
- Compréhension des réponses par LLM (Mistral) en JSON strict ; les alertes cliniques sont décidées par du code déterministe
- Évaluation sur 500 appels simulés : 94,6 % de décisions correctes
- Intégration à l'hôpital : HL7 v2.2 via Mirth Connect, SSO Keycloak/SAML2 sur l'Active Directory

Le code est privé (données de santé).

## Projets publics

- [basketstats](https://github.com/OliverThys/basketstats) : statistiques de basket en direct, hors ligne puis synchronisées (FastAPI, React, PWA, event-sourcing)
- [RBBC_SGBDproject](https://github.com/OliverThys/RBBC_SGBDproject) : gestion d'un club de basket (Node/Express, Prisma, React, TypeScript)
- [MyNexus](https://github.com/OliverThys/MyNexus) : hub de productivité auto-hébergé (React, Express, Prisma, Docker)

## Outils

Python · FastAPI · PostgreSQL · Redis · Celery · TypeScript · React · Node.js · Docker · Asterisk · HL7 · n8n

## Contact

oliver.thys@maolys.com
