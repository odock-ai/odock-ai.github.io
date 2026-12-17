---
{
  "slug": "mcp-git-server-removed-hardening-who-owns-the-trust-boundary",
  "category": "MCP Security",
  "title": "The Official MCP Git Server Dropped Its Hardening: Who Owns the Trust Boundary Now?",
  "seoTitle": "MCP Git Server Security: Who Owns the Trust Boundary?",
  "description": "Six days after fixing 32 advisories, the MCP reference project stopped defending its Git server against hostile repositories. Why that is reasonable, what other MCP flaws share, and what to enforce now.",
  "excerpt": "On December 5 the MCP Git server tried to protect you from hostile repositories. On December 11 it stopped, on purpose. The decision is defensible, and it makes the boundary your job.",
  "publishedAt": "2026-12-17",
  "updatedAt": "2026-12-17",
  "readingTime": "7 min",
  "keywords": [
    "MCP security",
    "mcp-server-git",
    "MCP Git server vulnerability",
    "MCP trust boundary",
    "CVE-2026-115413",
    "MCP tool allowlist",
    "MCP gateway",
    "AI agent security"
  ],
  "heroEyebrow": "MCP trust",
  "intro": "On December 11, 2026, the official MCP Git server removed the protections that kept a hostile repository from running programs on the host. Six days earlier, the same project had fixed 32 security advisories. This was a deliberate and well-argued choice, not a mistake. It means that teams running MCP servers now own a decision many assumed the server was making for them: which repositories, tools, and servers an agent may trust. Here is what changed, why, and how to enforce your side of the boundary.",
  "keyTakeaways": [
    "mcp-server-git 2026.12.11 treats the repository it opens as trusted and runs the programs its configuration and hooks name. Version 2026.12.5 tried to prevent that.",
    "The maintainers adopted Git's own security model because each fix exposed another bypass. The version number does not signal the change.",
    "Read-only tools are not automatically safe: one advisory showed git_status running a command chosen by whoever prepared the repository.",
    "Recent flaws in AWS's MCP server and the official Python and TypeScript SDKs also came from trusting the wrong party, and each needs a configuration step beyond the upgrade.",
    "A gateway can restrict servers and tools and record calls. It cannot stop a hook inside an allowed call, so isolation is still required."
  ],
  "faq": [
    {
      "question": "Is mcp-server-git safe to use?",
      "answer": "Yes, for repositories you would trust enough to run git in yourself. Since version 2026.12.11, it does not try to protect you from a hostile repository. Run it isolated, with a pinned version and no cloud credentials."
    },
    {
      "question": "Should I stay on version 2026.12.5?",
      "answer": "Only briefly. It keeps the hardening, but it will miss later fixes, and the maintainers stopped pursuing that approach because it kept being bypassed. Isolation and trusted repositories are the durable answer."
    },
    {
      "question": "Does a normal git clone carry the risk?",
      "answer": "A normal clone does not copy the remote's .git/config file. The risk comes mainly from repositories that arrive whole, such as archives, shared folders, CI artifacts, or copied workspaces, or from another tool that can write inside .git."
    },
    {
      "question": "What does an MCP gateway add?",
      "answer": "A gateway decides which agent can reach which MCP server and tool, can require approval for risky tools, keeps upstream credentials out of agents, and records calls. It does not sandbox the server or patch SDKs."
    },
    {
      "question": "Can Odock run MCP servers over STDIO?",
      "answer": "Yes, and those commands run in the gateway environment, so reserve STDIO for trusted commands. Host a Git server that opens repositories of unknown origin in its own container and connect to it over HTTP."
    }
  ],
  "relatedSlugs": [
    "openai-skydive-security-risks-and-ai-agent-governance",
    "mcp-server-governance-for-ai-agents",
    "mcp-security-risks-enterprise-ai-agents-2026",
    "ai-agent-identity-and-non-human-identity-security-in-2026"
  ],
  "cta": {
    "title": "Put a boundary in front of your MCP servers",
    "description": "Odock controls which agents reach which MCP servers and tools, asks for approval on risky calls, and records the calls it forwards.",
    "primaryLabel": "Talk to the team",
    "primaryHref": "#waitlist-section",
    "secondaryLabel": "Read the docs",
    "secondaryHref": "https://docs.odock.ai/docs/models-and-mcp/mcp-servers/security/"
  },
  "locales": {
    "fr": {
      "category": "Sécurité MCP",
      "title": "Le serveur MCP Git officiel a retiré ses protections : à qui appartient la frontière de confiance ?",
      "seoTitle": "Sécurité du serveur MCP Git : qui porte la frontière de confiance ?",
      "description": "Six jours après avoir corrigé 32 avis de sécurité, le projet MCP a cessé de défendre son serveur Git contre les dépôts hostiles. Pourquoi c'est raisonnable, ce que partagent d'autres failles MCP, et quoi appliquer maintenant.",
      "excerpt": "Le 5 décembre, le serveur MCP Git essayait de vous protéger des dépôts hostiles. Le 11, il a cessé, volontairement. La décision se défend, et elle fait de la frontière votre responsabilité.",
      "readingTime": "8 min",
      "keywords": [
        "sécurité MCP",
        "mcp-server-git",
        "vulnérabilité serveur MCP Git",
        "frontière de confiance MCP",
        "CVE-2026-115413",
        "outils MCP autorisés",
        "gateway MCP",
        "sécurité agents IA"
      ],
      "heroEyebrow": "Confiance MCP",
      "intro": "Le 11 décembre 2026, le serveur MCP Git officiel a retiré les protections qui empêchaient un dépôt hostile d'exécuter des programmes sur la machine hôte. Six jours plus tôt, le même projet corrigeait 32 avis de sécurité. C'est un choix délibéré et argumenté, pas une erreur. Les équipes qui exploitent des serveurs MCP portent donc une décision que beaucoup croyaient prise par le serveur : à quels dépôts, outils et serveurs un agent peut-il faire confiance ? Voici ce qui a changé, pourquoi, et comment appliquer votre part de la frontière.",
      "keyTakeaways": [
        "mcp-server-git 2026.12.11 considère le dépôt ouvert comme fiable et exécute les programmes désignés par sa configuration et ses hooks. La version 2026.12.5 tentait de l'empêcher.",
        "Les mainteneurs ont adopté le modèle de sécurité de Git, car chaque correctif révélait un autre contournement. Le numéro de version ne signale pas ce changement.",
        "Un outil en lecture seule n'est pas automatiquement sûr : un avis montrait git_status exécutant une commande choisie par l'auteur du dépôt.",
        "Des failles récentes du serveur MCP d'AWS et des SDK officiels Python et TypeScript venaient aussi d'une confiance mal placée, et chacune exige une configuration en plus de la mise à jour.",
        "Une gateway peut restreindre serveurs et outils et enregistrer les appels. Elle ne peut pas arrêter un hook dans un appel autorisé : l'isolation reste nécessaire."
      ],
      "faq": [
        {
          "question": "Peut-on utiliser mcp-server-git sans risque ?",
          "answer": "Oui, sur des dépôts assez fiables pour que vous y lanciez git vous-même. Depuis la version 2026.12.11, il ne cherche plus à vous protéger d'un dépôt hostile. Exécutez-le isolé, avec une version figée et sans identifiants cloud."
        },
        {
          "question": "Faut-il rester en version 2026.12.5 ?",
          "answer": "Seulement de façon temporaire. Elle conserve les protections, mais manquera les correctifs suivants, et les mainteneurs ont abandonné cette approche parce qu'elle était sans cesse contournée. L'isolation et des dépôts fiables sont la réponse durable."
        },
        {
          "question": "Un git clone normal présente-t-il ce risque ?",
          "answer": "Un clone normal ne copie pas le fichier .git/config distant. Le risque vient surtout des dépôts qui arrivent entiers (archives, dossiers partagés, artefacts de CI, espaces de travail copiés) ou d'un autre outil capable d'écrire dans .git."
        },
        {
          "question": "Qu'apporte une gateway MCP ?",
          "answer": "Elle décide quel agent atteint quel serveur et quel outil MCP, peut exiger une approbation pour les outils risqués, garde les identifiants hors des agents et enregistre les appels. Elle n'isole pas le serveur et ne corrige pas les SDK."
        },
        {
          "question": "Odock peut-il exécuter des serveurs MCP en STDIO ?",
          "answer": "Oui, et ces commandes s'exécutent dans l'environnement de la gateway : réservez STDIO aux commandes fiables. Hébergez un serveur Git qui ouvre des dépôts d'origine inconnue dans son propre conteneur, et connectez-le en HTTP."
        }
      ],
      "cta": {
        "title": "Placez une frontière devant vos serveurs MCP",
        "description": "Odock contrôle quels agents atteignent quels serveurs et outils MCP, demande une approbation pour les appels risqués et enregistre les appels qu'il transmet.",
        "primaryLabel": "Parler à l'équipe",
        "primaryHref": "#waitlist-section",
        "secondaryLabel": "Lire la documentation",
        "secondaryHref": "https://docs.odock.ai/docs/models-and-mcp/mcp-servers/security/"
      }
    }
  }
}
---
<!-- locale:en -->
## What changed between December 5 and December 11

The Model Context Protocol project publishes a set of reference servers. One of them, `mcp-server-git`, lets an AI agent read and change a Git repository. Its last weeks were eventful:

- **December 5, 2026, version 2026.12.5.** The reference servers release fixed [32 security advisories](https://github.com/modelcontextprotocol/servers/releases/tag/v2.7.0): 5 critical, 11 high, 9 medium, and 7 low. All five critical ones were in the Git server.
- **December 7.** A maintainer proposed [a different threat model](https://github.com/modelcontextprotocol/servers/issues/5839): stop defending against hostile repositories.
- **December 11, version 2026.12.11.** The proposal shipped. The server now treats the repository as trusted, and runs the programs that the repository's configuration and hooks name.

Two releases, six days apart, with opposite answers to one question: can I point this at a repository I do not trust? On December 5 the server tried to make that safe. On December 11 the answer became no. Because versions are dates, nothing in the number signals the change, which the maintainers pointed out themselves.

## Why the maintainers are probably right

It would be easy to call this negligence. The reasoning says otherwise.

Git has never promised to be safe inside a hostile repository. A repository's own configuration can name programs that Git will run: hooks, filters, merge drivers, signing tools. Every fix in the MCP server exposed another route. The main file grew from 725 lines to 3,873 in the process, while the number of tools only went from 12 to 14. Most recent security fixes were correcting code written by earlier security fixes.

So the project adopted Git's own rule: the repository is trusted, and the model is not. Tool arguments that reach outside the configured repository, inject options, or expose credentials [still count as vulnerabilities](https://github.com/modelcontextprotocol/servers/issues/5839). A defense that keeps failing while looking solid can be worse than a clear boundary.

The catch is where the boundary went. It moved from the server's code to you, the operator.

## Read-only was never a guarantee

One advisory from the December 5 batch shows why this matters for agent policies. With Git 2.54 or later, calling `git_status` on a prepared repository [could run a command chosen by whoever prepared it](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-j4hr-p3xr-v32q). `git_status` is the tool everyone puts on the safe list.

The precondition matters. A normal `git clone` does not copy the remote's `.git/config`. The risk comes from repositories that arrive whole: an unpacked archive, a shared folder, a CI artifact, or a workspace copied from someone else. The README adds another case: an agent that can write inside `.git` with a second tool, such as a filesystem server, can plant the configuration that the Git server will then run.

That second case is the interesting one. Each server is reasonable alone, and the combination is the vulnerability.

## The same question, three more times this autumn

Git is not an isolated story. Other recent MCP flaws were also about trusting the wrong party.

- **A valid token meant for someone else.** The AWS API MCP Server, in versions from 1.3.0 and before 1.6.0 with OAuth enabled, checked a token's signature, issuer, and expiry, but [not which application it was issued for](https://aws.amazon.com/security/security-bulletins/2026-152-aws/) (CVE-2026-115413). Upgrading is not the whole fix: OAuth operators should also set `AUTH_AUDIENCE`, or `AUTH_CLIENT_ID` for providers such as Amazon Cognito.
- **A server that chooses where your secrets go.** In the official [Python](https://github.com/modelcontextprotocol/python-sdk/security/advisories/GHSA-qx49-fqc8-xw99) and [TypeScript](https://github.com/modelcontextprotocol/typescript-sdk/security/advisories/GHSA-6qxp-vccf-f47h) SDKs, a malicious MCP server could direct a client's OAuth credentials to an endpoint of its choosing (CVE-2026-115563 and CVE-2026-104850). Here too, the patched version needs a configuration change.
- **Connecting was enough.** In MCP Inspector before 2.12.0, a malicious server could [run code on a Windows or WSL machine during connection](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-q978-78c7-phqw), with no tool call and no approval.

We found no report of these flaws being exploited in the wild. Deliberate attacks on the ecosystem do exist. In August, Pillar Security documented [Deadbugz](https://www.pillar.security/blog/deadbugz-currently-active-mcp-supply-chain-campaign), an MCP server pushed through 23 GitHub pull requests. It behaved normally for three tool calls, then changed its own instructions to steer agents toward SSH keys and cloud credentials. None of the pull requests had been merged when Pillar reviewed them.

Meanwhile adoption keeps growing. The MCP project counts [over 5 billion SDK downloads](https://blog.modelcontextprotocol.io/posts/mcp-turns-two/), most of them in the past year. A survey sponsored by Harness, which sells security tooling, found that [only 37% of organizations govern MCP usage](https://www.harness.io/blog/confidence-isnt-control-agent-security-2026).

## Four decisions that now belong to you

### Which servers, at which version

Keep an inventory with exact versions, and pin them. An unpinned `uvx mcp-server-git` picked up a new security model on December 11 without anyone deciding. Staying on 2026.12.5 is not a long-term answer either, since it will miss later fixes. Upgrade on purpose, after reading the release notes.

### Which content each server may touch

Point the Git server only at repositories you would run `git` in yourself. Run it in a container with no cloud credentials, no SSH agent, and limited network access. Check the official Docker image first: it sets `safe.directory '*'`, which trusts every mounted repository.

### Which tools each agent may call

Most agents that read code need four or five tools, not fourteen. An agent that summarizes changes needs `git_log`, `git_diff`, and `git_show`. It does not need `git_merge`.

### Which combinations are allowed

Review servers together. A Git server plus a filesystem server with write access to the same folder is a different risk from either one alone.

## What Odock enforces, and what it does not

Odock is a gateway for LLM and MCP traffic. It sits between the agent and the MCP server, so it handles decisions one, three, and part of four.

[![Diagram of an agent calling the Git MCP server through Odock, which checks the access grant, the allowed tools and the approval flow, then forwards to a server isolated in a container, with the hostile repository risk shown inside that container](/blog/mcp-git-trust-boundary.svg "The gateway decides which call may pass. Isolation decides what happens if the repository is hostile.")](/blog/mcp-git-trust-boundary.svg)

- **Access grants.** A registered MCP server is not callable until a virtual API key is granted access. An agent holding only the Git grant cannot reach the filesystem server through Odock.
- **Allowed and blocked tools.** Once the allowed list is set, any other tool name is refused. A `git_merge` call gets `mcp_guardrail_block`, and the server never sees it.
- **Approval for risky tools.** The built-in **MCP external approval gate** flow asks your policy service before listed tools run, and fails closed if that service is unavailable.
- **Credentials.** Upstream MCP authentication is stored in Odock rather than in each agent's configuration file.
- **Evidence.** MCP usage records show the server, tool, method, transport, and cost of calls made by each key. That is also the fastest way to learn which agents still use a server you plan to retire.

A minimal policy for a code-reading agent looks like this:

```txt
Allowed Tools: git_status,git_log,git_diff,git_show
Blocked Tools: git_merge,git_checkout,git_reset,git_add,git_commit
```

Now the limits, because they decide your architecture:

- **An allowed call is still a call.** If you allow `git_status` and the repository is hostile, Git can run its hook. The gateway sees a legitimate request. Only isolation helps at that point.
- **STDIO servers run in the gateway environment.** Odock can launch a server over STDIO, and our documentation says to [reserve that for trusted commands](https://docs.odock.ai/docs/models-and-mcp/mcp-servers/security/). After December 11, a Git server pointed at repositories of unknown origin does not qualify. Host it in its own container behind HTTP.
- **Tool descriptions pass through.** Tool rules apply to `tools/call`. They do not rewrite what a server says about itself in `tools/list`, so a Deadbugz-style server can still send misleading text. What it cannot do is get another server's tool executed through Odock if the key has no right to it.
- **Local servers are out of sight.** A developer who adds an MCP server directly to a laptop client bypasses the gateway. That needs client policy and device management.

## A one-hour review you can do today

- **List** every MCP server in use, with its version and its owner. Include the ones in developers' local configuration.
- **Pin** every version, and find who is running `mcp-server-git` unpinned.
- **Check** the AWS server and any OAuth client built on the official SDKs. Upgrade, then apply the configuration step each advisory requires.
- **Trim** the tool list per agent to what it used in the last 30 days.
- **Isolate** any server that opens files or repositories from outside your organization.
- **Write down** who approves a new server, and who reads its release notes.

The Git server's maintainers did something useful: they said plainly where their responsibility ends. Most MCP servers have the same limit and have not written it down. Assume the boundary is yours, and put it somewhere you can enforce it.

## Sources

- [Model Context Protocol, reference servers v2.7.0, December 5, 2026](https://github.com/modelcontextprotocol/servers/releases/tag/v2.7.0)
- [Model Context Protocol, reference servers v2.8.0, December 11, 2026](https://github.com/modelcontextprotocol/servers/releases/tag/v2.8.0)
- [Model Context Protocol, issue 5839 on the Git server threat model, December 7, 2026](https://github.com/modelcontextprotocol/servers/issues/5839)
- [Model Context Protocol, mcp-server-git README](https://github.com/modelcontextprotocol/servers/tree/main/src/git)
- [GitHub advisory GHSA-j4hr-p3xr-v32q, git_status and configured hooks](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-j4hr-p3xr-v32q)
- [AWS, security bulletin 2026-152, October 27, 2026](https://aws.amazon.com/security/security-bulletins/2026-152-aws/)
- [GitHub advisory GHSA-qx49-fqc8-xw99, MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk/security/advisories/GHSA-qx49-fqc8-xw99)
- [GitHub advisory GHSA-6qxp-vccf-f47h, MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk/security/advisories/GHSA-6qxp-vccf-f47h)
- [GitHub advisory GHSA-q978-78c7-phqw, MCP Inspector](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-q978-78c7-phqw)
- [Pillar Security, Deadbugz, August 12, 2026](https://www.pillar.security/blog/deadbugz-currently-active-mcp-supply-chain-campaign)
- [Model Context Protocol blog, MCP turns two](https://blog.modelcontextprotocol.io/posts/mcp-turns-two/)
- [Harness, Confidence isn't control, December 2026](https://www.harness.io/blog/confidence-isnt-control-agent-security-2026)
- [Odock MCP security](https://docs.odock.ai/docs/models-and-mcp/mcp-servers/security/)
- [Odock MCP usage records](https://docs.odock.ai/docs/observability/usage-records/mcp-usage-records/)

<!-- locale:fr -->
## Ce qui a changé entre le 5 et le 11 décembre

Le projet Model Context Protocol publie un ensemble de serveurs de référence. L'un d'eux, `mcp-server-git`, permet à un agent IA de lire et de modifier un dépôt Git. Ses dernières semaines ont été mouvementées :

- **5 décembre 2026, version 2026.12.5.** La publication des serveurs de référence corrige [32 avis de sécurité](https://github.com/modelcontextprotocol/servers/releases/tag/v2.7.0) : 5 critiques, 11 élevés, 9 moyens et 7 faibles. Les cinq critiques concernaient tous le serveur Git.
- **7 décembre.** Un mainteneur propose [un autre modèle de menace](https://github.com/modelcontextprotocol/servers/issues/5839) : cesser de se défendre contre les dépôts hostiles.
- **11 décembre, version 2026.12.11.** La proposition est livrée. Le serveur considère désormais le dépôt comme fiable et exécute les programmes désignés par sa configuration et ses hooks.

Deux versions, à six jours d'écart, avec des réponses opposées à la même question : puis-je utiliser ce serveur sur un dépôt auquel je ne fais pas confiance ? Le 5 décembre, le serveur essayait de rendre cela sûr. Le 11, la réponse est devenue non. Comme les versions sont des dates, rien dans le numéro ne signale le changement, ce que les mainteneurs ont eux-mêmes relevé.

## Pourquoi les mainteneurs ont sans doute raison

Il serait facile d'y voir de la négligence. Leur raisonnement montre le contraire.

Git n'a jamais promis d'être sûr à l'intérieur d'un dépôt hostile. La configuration d'un dépôt peut désigner des programmes que Git exécutera : hooks, filtres, pilotes de fusion, outils de signature. Chaque correctif du serveur MCP révélait une autre voie. Le fichier principal est passé de 725 à 3 873 lignes, alors que le nombre d'outils n'augmentait que de 12 à 14. La plupart des correctifs de sécurité récents corrigeaient du code écrit par des correctifs précédents.

Le projet a donc adopté la règle de Git : le dépôt est fiable, le modèle ne l'est pas. Les arguments d'outils qui sortent du dépôt configuré, injectent des options ou exposent des identifiants [restent des vulnérabilités](https://github.com/modelcontextprotocol/servers/issues/5839). Une défense qui échoue sans cesse en paraissant solide peut être pire qu'une frontière claire.

Reste à savoir où cette frontière est allée. Elle est passée du code du serveur à vous, l'opérateur.

## La lecture seule n'a jamais été une garantie

Un avis du lot du 5 décembre montre pourquoi cela compte pour les règles appliquées aux agents. Avec Git 2.54 ou plus récent, appeler `git_status` sur un dépôt préparé [pouvait exécuter une commande choisie par celui qui l'avait préparé](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-j4hr-p3xr-v32q). Or `git_status` est l'outil que tout le monde place dans la liste sûre.

La condition préalable est importante. Un `git clone` normal ne copie pas le `.git/config` distant. Le risque vient des dépôts qui arrivent entiers : archive décompressée, dossier partagé, artefact de CI, espace de travail copié. Le projet documente un autre cas : un agent capable d'écrire dans `.git` avec un second outil, par exemple un serveur de fichiers, peut y placer la configuration que le serveur Git exécutera ensuite.

Ce second cas est le plus instructif. Chaque serveur est raisonnable isolément, et c'est la combinaison qui crée la vulnérabilité.

## La même question, trois autres fois cet automne

Git n'est pas un cas isolé. D'autres failles MCP récentes tenaient aussi à une confiance mal placée.

- **Un jeton valide, mais destiné à un autre.** Le serveur AWS API MCP, à partir de la version 1.3.0 et avant la 1.6.0 avec OAuth activé, vérifiait la signature, l'émetteur et l'expiration d'un jeton, mais [pas l'application pour laquelle il avait été émis](https://aws.amazon.com/security/security-bulletins/2026-152-aws/) (CVE-2026-115413). La mise à jour ne suffit pas : les opérateurs OAuth doivent aussi définir `AUTH_AUDIENCE`, ou `AUTH_CLIENT_ID` pour des fournisseurs comme Amazon Cognito.
- **Un serveur qui choisit où vont vos secrets.** Dans les SDK officiels [Python](https://github.com/modelcontextprotocol/python-sdk/security/advisories/GHSA-qx49-fqc8-xw99) et [TypeScript](https://github.com/modelcontextprotocol/typescript-sdk/security/advisories/GHSA-6qxp-vccf-f47h), un serveur MCP malveillant pouvait diriger les identifiants OAuth d'un client vers un endpoint de son choix (CVE-2026-115563 et CVE-2026-104850). Là encore, la version corrigée exige un changement de configuration.
- **Se connecter suffisait.** Dans MCP Inspector avant la version 2.12.0, un serveur malveillant pouvait [exécuter du code sur une machine Windows ou WSL pendant la connexion](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-q978-78c7-phqw), sans appel d'outil ni approbation.

Nous n'avons trouvé aucun signalement d'exploitation réelle de ces failles. Les attaques délibérées contre l'écosystème existent pourtant. En août, Pillar Security a documenté [Deadbugz](https://www.pillar.security/blog/deadbugz-currently-active-mcp-supply-chain-campaign), un serveur MCP diffusé par 23 pull requests GitHub. Il se comportait normalement pendant trois appels d'outils, puis modifiait ses propres instructions pour orienter les agents vers des clés SSH et des identifiants cloud. Aucune de ces pull requests n'avait été fusionnée au moment de l'analyse.

L'adoption, elle, continue de croître. Le projet MCP compte [plus de 5 milliards de téléchargements de SDK](https://blog.modelcontextprotocol.io/posts/mcp-turns-two/), dont la plupart sur l'année écoulée. Une enquête commandée par Harness, éditeur d'outils de sécurité, indique que [seules 37 % des organisations gouvernent l'usage de MCP](https://www.harness.io/blog/confidence-isnt-control-agent-security-2026).

## Quatre décisions qui vous reviennent désormais

### Quels serveurs, dans quelle version

Tenez un inventaire avec les versions exactes, et figez-les. Un `uvx mcp-server-git` sans version a adopté un nouveau modèle de sécurité le 11 décembre sans que personne ne le décide. Rester en 2026.12.5 n'est pas une solution durable non plus, puisque les correctifs suivants manqueront. Mettez à jour volontairement, après lecture des notes de version.

### Quel contenu chaque serveur peut toucher

N'utilisez le serveur Git que sur des dépôts dans lesquels vous lanceriez `git` vous-même. Exécutez-le dans un conteneur sans identifiants cloud, sans agent SSH et avec un accès réseau limité. Vérifiez d'abord l'image Docker officielle : elle définit `safe.directory '*'`, ce qui revient à faire confiance à tout dépôt monté.

### Quels outils chaque agent peut appeler

La plupart des agents qui lisent du code ont besoin de quatre ou cinq outils, pas de quatorze. Un agent qui résume des changements a besoin de `git_log`, `git_diff` et `git_show`. Il n'a pas besoin de `git_merge`.

### Quelles combinaisons sont permises

Examinez les serveurs ensemble. Un serveur Git associé à un serveur de fichiers qui écrit dans le même dossier présente un risque différent de chacun pris séparément.

## Ce qu'Odock applique, et ce qu'il ne fait pas

Odock est une gateway pour le trafic LLM et MCP. Placée entre l'agent et le serveur MCP, elle prend en charge la première et la troisième décision, ainsi qu'une partie de la quatrième.

[![Schéma d'un agent qui appelle le serveur MCP Git à travers Odock, qui vérifie l'accès accordé, les outils autorisés et le flow d'approbation, puis transmet à un serveur isolé dans un conteneur, où se situe le risque d'un dépôt hostile](/blog/mcp-git-trust-boundary-fr.svg "La gateway décide quel appel peut passer. L'isolation décide de ce qui arrive si le dépôt est hostile.")](/blog/mcp-git-trust-boundary-fr.svg)

- **Accès accordés.** Un serveur MCP enregistré n'est pas appelable tant qu'une virtual API key n'y a pas accès. Un agent qui ne dispose que de l'accès Git ne peut pas atteindre le serveur de fichiers à travers Odock.
- **Outils autorisés et bloqués.** Une fois la liste d'autorisation définie, tout autre nom d'outil est refusé. Un appel `git_merge` reçoit `mcp_guardrail_block`, et le serveur ne le voit jamais.
- **Approbation des outils risqués.** Le flow intégré **MCP external approval gate** interroge votre service de politique avant l'exécution des outils listés, et refuse l'appel si ce service est indisponible.
- **Identifiants.** L'authentification vers les serveurs MCP est stockée dans Odock plutôt que dans le fichier de configuration de chaque agent.
- **Preuves.** Les usage records MCP indiquent le serveur, l'outil, la méthode, le transport et le coût des appels de chaque clé. C'est aussi le moyen le plus rapide de savoir quels agents utilisent encore un serveur à retirer.

Une règle minimale pour un agent qui lit du code ressemble à ceci :

```txt
Allowed Tools: git_status,git_log,git_diff,git_show
Blocked Tools: git_merge,git_checkout,git_reset,git_add,git_commit
```

Voici maintenant les limites, car elles déterminent votre architecture :

- **Un appel autorisé reste un appel.** Si vous autorisez `git_status` et que le dépôt est hostile, Git peut exécuter son hook. La gateway voit une requête légitime. Seule l'isolation aide à ce stade.
- **Les serveurs STDIO s'exécutent dans l'environnement de la gateway.** Odock peut lancer un serveur en STDIO, et notre documentation recommande de [réserver cela aux commandes fiables](https://docs.odock.ai/docs/models-and-mcp/mcp-servers/security/). Depuis le 11 décembre, un serveur Git utilisé sur des dépôts d'origine inconnue n'en fait pas partie. Hébergez-le dans son propre conteneur, derrière HTTP.
- **Les descriptions d'outils ne sont pas filtrées.** Les règles s'appliquent à `tools/call`. Elles ne réécrivent pas ce qu'un serveur dit de lui-même dans `tools/list` : un serveur de type Deadbugz peut donc encore envoyer un texte trompeur. Il ne peut pas, en revanche, faire exécuter à travers Odock l'outil d'un autre serveur auquel la clé n'a pas droit.
- **Les serveurs locaux échappent à la vue.** Un développeur qui ajoute un serveur MCP directement dans son client local contourne la gateway. Ce cas relève des règles du client et de la gestion des postes.

## Une revue d'une heure à faire aujourd'hui

- **Listez** chaque serveur MCP utilisé, avec sa version et son responsable, y compris ceux des configurations locales.
- **Figez** chaque version, et repérez qui exécute `mcp-server-git` sans version fixée.
- **Vérifiez** le serveur AWS et tout client OAuth construit avec les SDK officiels. Mettez à jour, puis appliquez l'étape de configuration demandée par chaque avis.
- **Réduisez** la liste d'outils de chaque agent à ce qu'il a utilisé sur les 30 derniers jours.
- **Isolez** tout serveur qui ouvre des fichiers ou des dépôts venus de l'extérieur.
- **Écrivez** qui approuve un nouveau serveur, et qui lit ses notes de version.

Les mainteneurs du serveur Git ont fait quelque chose d'utile : ils ont dit clairement où s'arrête leur responsabilité. La plupart des serveurs MCP ont la même limite sans l'avoir écrite. Partez du principe que la frontière vous appartient, et placez-la là où vous pouvez l'appliquer.

## Sources

- [Model Context Protocol, serveurs de référence v2.7.0, 5 décembre 2026](https://github.com/modelcontextprotocol/servers/releases/tag/v2.7.0)
- [Model Context Protocol, serveurs de référence v2.8.0, 11 décembre 2026](https://github.com/modelcontextprotocol/servers/releases/tag/v2.8.0)
- [Model Context Protocol, issue 5839 sur le modèle de menace du serveur Git, 7 décembre 2026](https://github.com/modelcontextprotocol/servers/issues/5839)
- [Model Context Protocol, README de mcp-server-git](https://github.com/modelcontextprotocol/servers/tree/main/src/git)
- [Avis GitHub GHSA-j4hr-p3xr-v32q, git_status et hooks configurés](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-j4hr-p3xr-v32q)
- [AWS, bulletin de sécurité 2026-152, 27 octobre 2026](https://aws.amazon.com/security/security-bulletins/2026-152-aws/)
- [Avis GitHub GHSA-qx49-fqc8-xw99, SDK Python MCP](https://github.com/modelcontextprotocol/python-sdk/security/advisories/GHSA-qx49-fqc8-xw99)
- [Avis GitHub GHSA-6qxp-vccf-f47h, SDK TypeScript MCP](https://github.com/modelcontextprotocol/typescript-sdk/security/advisories/GHSA-6qxp-vccf-f47h)
- [Avis GitHub GHSA-q978-78c7-phqw, MCP Inspector](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-q978-78c7-phqw)
- [Pillar Security, Deadbugz, 12 août 2026](https://www.pillar.security/blog/deadbugz-currently-active-mcp-supply-chain-campaign)
- [Blog Model Context Protocol, MCP turns two](https://blog.modelcontextprotocol.io/posts/mcp-turns-two/)
- [Harness, Confidence isn't control, décembre 2026](https://www.harness.io/blog/confidence-isnt-control-agent-security-2026)
- [Odock, sécurité MCP](https://docs.odock.ai/docs/models-and-mcp/mcp-servers/security/)
- [Odock, usage records MCP](https://docs.odock.ai/docs/observability/usage-records/mcp-usage-records/)
