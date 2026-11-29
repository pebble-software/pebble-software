<p align="center">
  <img src="assets/banner.svg" alt="Hi, I'm Daniel. Co-founder of Pebble Software, full-stack engineer building software for early education providers." width="100%" />
</p>

<p align="center">
  <a href="https://pebble.software"><img src="https://img.shields.io/badge/pebble.software-19D49A?style=for-the-badge&logo=googlechrome&logoColor=black" alt="pebble.software" /></a>
  <img src="https://img.shields.io/badge/Pebble_UI-F2609A?style=for-the-badge&logo=shadcnui&logoColor=black" alt="Pebble UI" />
  <img src="https://img.shields.io/badge/Cape_Town,_South_Africa-FFCC1A?style=for-the-badge&logo=googlemaps&logoColor=black" alt="Cape Town, South Africa" />
</p>

<br />

## 👋 About me

I'm a self-taught full-stack engineer and co-founder of **[Pebble Software](https://pebble.software)**. We build software for industries the big platforms overlook, starting with **early education providers**: centres that still run on paper forms, spreadsheets and goodwill.

I work across the whole product, from data models and edge infrastructure to the last hover state. I like boring, reliable systems with bold, joyful interfaces on top.

- 🌱 Lead engineer on **Pebble ECS**, our platform for early education providers
- 🎨 Creator of **Pebble UI**, the neo-brutalist component library behind every Pebble app
- ⚡ Everything ships on the edge: **Cloudflare Workers**, Durable Objects and Workflows
- 🧪 Tests come with the feature, not after it
- 📍 Based in Cape Town 🇿🇦

<br />

<p align="center">
  <img src="assets/stats.svg" alt="870+ commits across Pebble repos. 40+ components in Pebble UI. 90+ test suites in Pebble ECS. One Cloudflare Worker per customer." width="100%" />
</p>

<br />

## 🧱 What I'm building

<table>
  <tr>
    <td width="150" align="center" valign="top">
      <img src="assets/ecs.svg" alt="Pebble ECS logo" width="120" />
    </td>
    <td valign="top">
      <h3>🌱 Pebble ECS <sub><sup>· lead engineer</sup></sub></h3>
      <p>The all-in-one platform early education providers run their day on. It covers <b>registration and enrolment</b>, <b>IPPs and screening forms</b>, <b>assessments, goals and report cards</b>, <b>attendance and instructional time</b>, <b>e-signatures</b>, team chat and a <b>parent portal</b>.</p>
      <p>A Next.js app compiled with <b>vinext</b> and served from <b>Cloudflare Workers</b>, with MongoDB behind a Durable Object data layer. Every customer gets their own Worker, rolled out automatically by a Cloudflare Workflow on each push to <code>prod</code>.</p>
      <p>
        <img src="https://img.shields.io/badge/Next.js-000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
        <img src="https://img.shields.io/badge/React_Server_Components-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React Server Components" />
        <img src="https://img.shields.io/badge/Workers-F38020?style=flat-square&logo=cloudflareworkers&logoColor=white" alt="Cloudflare Workers" />
        <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB" />
        <img src="https://img.shields.io/badge/TanStack_Query-FF4154?style=flat-square&logo=reactquery&logoColor=white" alt="TanStack Query" />
        <img src="https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white" alt="Zod" />
        <img src="https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white" alt="Vitest" />
      </p>
    </td>
  </tr>
  <tr>
    <td width="150" align="center" valign="top">
      <img src="assets/ui.svg" alt="Pebble UI illustration" width="120" />
    </td>
    <td valign="top">
      <h3>🎨 Pebble UI <sub><sup>· creator</sup></sub></h3>
      <p>A bold, <b>neo-brutalist React component library</b>: thick borders, hard shadows and bright accents, with a soft and friendly feel. It has 40+ accessible components, from buttons and dialogs to signature pads and clustered maps. They're built on <b>Base UI</b> primitives and ship as source code through a <b>shadcn registry</b>, so you own every line.</p>
      <p>
        <img src="https://img.shields.io/badge/Base_UI-000?style=flat-square&logo=baseui&logoColor=white" alt="Base UI" />
        <img src="https://img.shields.io/badge/Tailwind_v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS v4" />
        <img src="https://img.shields.io/badge/Storybook-FF4785?style=flat-square&logo=storybook&logoColor=white" alt="Storybook" />
        <img src="https://img.shields.io/badge/shadcn_registry-000?style=flat-square&logo=shadcnui&logoColor=white" alt="shadcn registry" />
      </p>

```bash
pnpm dlx shadcn@latest add https://ui.pebble.software/r/all.json
```

  </td>
  </tr>
  <tr>
    <td width="150" align="center" valign="top">
      <img src="assets/cloud.svg" alt="Pebble Cloud logo" width="120" />
    </td>
    <td valign="top">
      <h3>☁️ Pebble Cloud <sub><sup>· the platform underneath</sup></sub></h3>
      <p>The control plane every Pebble app plugs into: tenants and deployments, <b>Stripe billing</b>, a form builder, reports and analytics, file storage and AI features. It's a <b>Hono</b> API on Workers with <b>D1 + Drizzle</b>, R2, Queues and Workflows, and a TanStack Router front end.</p>
      <p>
        <img src="https://img.shields.io/badge/Hono-E36002?style=flat-square&logo=hono&logoColor=white" alt="Hono" />
        <img src="https://img.shields.io/badge/D1_+_Drizzle-C5F74F?style=flat-square&logo=drizzle&logoColor=black" alt="D1 and Drizzle" />
        <img src="https://img.shields.io/badge/TanStack_Router-FF4154?style=flat-square&logo=tanstack&logoColor=white" alt="TanStack Router" />
        <img src="https://img.shields.io/badge/Stripe-635BFF?style=flat-square&logo=stripe&logoColor=white" alt="Stripe" />
      </p>
    </td>
  </tr>
</table>

<br />

## 🗺️ How it fits together

```mermaid
flowchart LR
    UI["🎨 Pebble UI<br/>component registry"]
    CLOUD["☁️ Pebble Cloud<br/>control plane"]
    ECS["🌱 Pebble ECS<br/>one Worker per customer"]
    CHAT["💬 Pebble Chat"]
    AUTH["🔐 Pebble Auth"]
    MONGO[("🍃 MongoDB<br/>via Durable Object")]
    EDGE[("🗄️ D1 · R2 · Queues")]

    UI -. components .-> ECS
    UI -. components .-> CLOUD
    UI -. components .-> CHAT
    CLOUD == "Workflows rollout" ==> ECS
    ECS -- "RPC" --> AUTH
    ECS --> MONGO
    CLOUD --> EDGE

    classDef ui fill:#F2609A,stroke:#0B0B0B,stroke-width:2px,color:#0B0B0B
    classDef cloud fill:#1E9BF0,stroke:#0B0B0B,stroke-width:2px,color:#0B0B0B
    classDef ecs fill:#FFCC1A,stroke:#0B0B0B,stroke-width:2px,color:#0B0B0B
    classDef svc fill:#DDFBEE,stroke:#0B0B0B,stroke-width:2px,color:#0B0B0B
    classDef data fill:#19D49A,stroke:#0B0B0B,stroke-width:2px,color:#0B0B0B
    class UI ui
    class CLOUD cloud
    class ECS ecs
    class CHAT,AUTH svc
    class MONGO,EDGE data
```

<br />

## ⚡ What I focus on

<table>
  <tr>
    <td width="33%" align="center" valign="top">
      <h3>🌍</h3>
      <b>Edge-native full stack</b><br />
      <sub>Server-rendered React on Cloudflare Workers, with state in Durable Objects, KV and D1, close to every user.</sub>
    </td>
    <td width="33%" align="center" valign="top">
      <h3>🏫</h3>
      <b>Modelling messy domains</b><br />
      <sub>Turning real education workflows like IPPs, screenings, report cards and signatures into clean data models.</sub>
    </td>
    <td width="33%" align="center" valign="top">
      <h3>🧩</h3>
      <b>Design systems</b><br />
      <sub>Accessible primitives, a strong visual identity, and components teams can install and own.</sub>
    </td>
  </tr>
  <tr>
    <td width="33%" align="center" valign="top">
      <h3>🚀</h3>
      <b>Multi-tenant delivery</b><br />
      <sub>Isolated per-customer deployments, rolled out automatically and safely from a single branch.</sub>
    </td>
    <td width="33%" align="center" valign="top">
      <h3>🧪</h3>
      <b>Tests that earn trust</b><br />
      <sub>Vitest unit and integration suites, in-memory MongoDB, MSW and Playwright smoke tests.</sub>
    </td>
    <td width="33%" align="center" valign="top">
      <h3>✨</h3>
      <b>Intentional UX</b><br />
      <sub>Haptics, keyboard-first command menus, fast feedback. Small details that make software feel calm.</sub>
    </td>
  </tr>
</table>

<br />

## 🧰 Toolbox

<p align="center">
  <b>Languages</b><br /><br />
  <img src="https://skillicons.dev/icons?i=ts,js,py,html,css" alt="TypeScript, JavaScript, Python, HTML, CSS" />
</p>

<p align="center">
  <b>Frontend</b><br /><br />
  <img src="https://skillicons.dev/icons?i=react,nextjs,vite,tailwind" alt="React, Next.js, Vite, Tailwind CSS" />
</p>

<p align="center">
  <b>Backend, edge & data</b><br /><br />
  <img src="https://skillicons.dev/icons?i=nodejs,cloudflare,workers,mongodb,sqlite" alt="Node.js, Cloudflare, Cloudflare Workers, MongoDB, SQLite / D1" />
</p>

<p align="center">
  <b>Tooling & design</b><br /><br />
  <img src="https://skillicons.dev/icons?i=pnpm,vitest,githubactions,docker,figma,ai,ps" alt="pnpm, Vitest, GitHub Actions, Docker, Figma, Illustrator, Photoshop" />
</p>

<br />

<p align="center">
  <img src="assets/divider.svg" alt="" width="100%" />
</p>

<p align="center">
  <b>Building something for an underserved industry? I'd love to hear about it.</b><br /><br />
  <a href="https://pebble.software"><img src="https://img.shields.io/badge/Say_hi_at_pebble.software-0B0B0B?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Say hi at pebble.software" /></a>
</p>
