# Personal Infrastructure & Homelab Server Setup

homelab/
├── README.md              ← the most important file, see below
├── docs/
│   ├── architecture.md    ← the diagram above, written up + why you chose each tool
│   └── troubleshooting.md ← real problems you hit and how you solved them
├── pihole/
│   └── docker-compose.yml
├── caddy/
│   ├── docker-compose.yml
│   └── Caddyfile
├── uptime-kuma/
│   └── docker-compose.yml
└── .github/
    └── workflows/
        └── lint.yml        ← GitHub Actions running docker-compose validation
