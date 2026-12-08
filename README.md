<!-- Theme: "Midnight" — accent #818cf8, background #0d1117. Change the hex values below to reskin everything. -->

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=200&color=0:0d1117,50:312e81,100:818cf8&text=Daniel%20Kaufmann&fontColor=e0e7ff&fontSize=52&fontAlignY=38&desc=Software%20Developer%20%C2%B7%20Switzerland&descAlignY=60&descSize=18&animation=fadeIn" alt="Daniel Kaufmann" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&duration=3000&pause=800&color=818CF8&center=true&vCenter=true&width=620&lines=Software+Developer+(Informatiker+EFZ);Fascinated+by+AI+automations%2C+Linux+and+Vim;Building+.NET+platforms+at+Informatic.org;On+my+way+into+cybersecurity+%F0%9F%9B%A1%EF%B8%8F" alt="Typing intro" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/daniel-kaufmann-5a90b5322"><img src="https://img.shields.io/badge/LinkedIn-Daniel%20Kaufmann-818cf8?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://github.com/Informatic-org"><img src="https://img.shields.io/badge/works%20at-Informatic.org-818cf8?style=flat-square&logo=github&logoColor=white" alt="Works at Informatic.org" /></a>
  <img src="https://komarev.com/ghpvc/?username=dk-slemani&style=flat-square&color=818cf8&label=profile+views" alt="Profile views" />
</p>

---

### 👋 About me

```csharp
var daniel = new Developer
{
    Role      = "Software Developer @ Informatic.org",
    Location  = "Switzerland 🇨🇭",
    Education = "Informatiker EFZ, Application Development (final grade 5.2 / 6)",
    Languages = ["German", "Kurdish", "English (C1)", "French (C1)"],
    Loves     = ["AI automations", "Linux", "living in Vim"],
    Learning  = "Cybersecurity",
    Motto     = "Turn messy real-world problems into reliable software."
};
```

### 🛠️ What I build at [Informatic.org](https://github.com/Informatic-org)

All of my current work happens in private repos at Informatic.org, where I'm building a system management platform with .NET:

- ⚡ **EV charging**: OCPP backends for charge-point management
- 🤖 **AI integration**: MCP servers (OAuth + Streamable HTTP) that expose business APIs to LLMs
- 🔐 **Identity**: authentication servers and login microservices
- 📊 **Business systems**: CRM APIs, point-of-sale views, management dashboards

### ⚙️ Ops & DevOps at Informatic.org

Besides writing the apps, I run the infrastructure they ship on: one test server and two production servers hosting around ten .NET services.

- 🚢 **GitOps rollout**: evaluated Kubernetes + Argo CD against Docker Compose + Komodo and chose Komodo for our small fleet. I then moved hand-started `docker run` containers into versioned Compose stacks that deploy automatically from Git.
- 🔁 **CI/CD pipelines**: GitHub Actions on self-hosted runners: `dotnet format` lint → tests → Docker build → push to our private registry → deploy via the Komodo API → health check. `develop` deploys to test, `main` to production.
- 🔐 **Secrets & identity hardening**: moved secrets out of config files and Git into server-side env files. I rotated the OIDC client secrets of all apps to unique per-client values without downtime, and persisted ASP.NET data-protection keys so signing keys survive redeploys.
- 🗄️ **Database operations**: replaced the shared `sa` login with least-privilege SQL Server logins per app, introduced Liquibase migrations, and tuned indexes against a 1M-product load-test dataset.
- 🌐 **Production deployments**: shipped an MCP server to production behind Cloudflare and nginx, deployed through the same Komodo pipeline.
- 🤖 **AI-assisted workflow**: rolled out the Claude Code GitHub Action across all org repos, so every new issue gets a ready-to-review pull request.
- 🧹 **Server housekeeping**: cut test-server disk usage from 84% to 47% with a clear image-retention and rollback policy, and self-host the team's docs (BookStack, Docmost).

### 🧭 Before that

- 🏢 **Swisscom AG**, Application Developer EFZ, Way-UP apprenticeship (2024–2026)
  Worked on a network management & migration app supporting the nationwide migration of **20,000+ services** from legacy infrastructure to modern platforms, plus inventory management software. *Java (Micronaut) · React (TypeScript) · Ruby on Rails*
- 🎓 **GIBB Berufsfachschule, Bern**, vocational school for the Informatiker EFZ (2024–2026), final grade **5.2 / 6**
- 🛡️ **SPARC**, Swiss Armed Forces pre-service cyber course (since 2023): cybersecurity fundamentals, IT administration, Python and Linux
- 📐 **Baccalauréat Général**, Maths & Informatique, École Française Danielle Mitterrand, Sulaymaniyah

### 🚀 Projects

- 🇨🇭 **German Learning App: Swiss Dialects** (school project at GIBB): helps immigrants learn practical Swiss German dialects using AI-generated content tailored to everyday integration.

### 🧰 Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=cs,dotnet,java,js,ts,py,ruby,bash,react,rails,postgres,mongodb,docker,githubactions,nginx,cloudflare,ubuntu,git,neovim,linuxhttps://skillicons.dev/icons?i=cs,dotnet,java,js,ts,py,ruby,bash,react,rails,postgres,mongodb,docker,git,neovim,linux&theme=dark&perline=8theme=darkhttps://skillicons.dev/icons?i=cs,dotnet,java,js,ts,py,ruby,bash,react,rails,postgres,mongodb,docker,git,neovim,linux&theme=dark&perline=8perline=10" alt="Tech stack" />
</p>

### 📈 GitHub activity

<p align="center">
  <img width="95%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=dk-slemani&theme=midnight_purple" alt="Profile details" />
</p>

<p align="center">
  <img height="165" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=dk-slemani&theme=midnight_purple" alt="GitHub stats" />
  <img height="165" src="https://streak-stats.demolab.com?user=dk-slemani&hide_border=true&background=0d1117&ring=818cf8&fire=a5b4fc&currStreakLabel=818cf8&sideLabels=c9d1d9&currStreakNum=e0e7ff&sideNums=e0e7ff&dates=8b949e&stroke=30363d" alt="Streak stats" />
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=100&color=0:818cf8,50:312e81,100:0d1117&section=footer" alt="" />
</p>
