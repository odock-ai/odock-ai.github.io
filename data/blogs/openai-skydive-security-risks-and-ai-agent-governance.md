---
{
  "slug": "openai-skydive-security-risks-and-ai-agent-governance",
  "category": "AI Security",
  "title": "OpenAI Skydive Can Operate Your Mac: What It Changes, What It Risks, and What You Can Govern",
  "seoTitle": "OpenAI Skydive: Security Risks and AI Agent Governance",
  "description": "OpenAI Skydive lets ChatGPT see and operate a Mac in real time. What it changes, the security risks it creates, and which agent actions, MCP calls, and LLM tools a gateway can track and block.",
  "excerpt": "Skydive turns a sentence into clicks across every application you are signed in to. Here is what is new, where the risk sits, and which controls work on it, including the ones a gateway cannot provide.",
  "publishedAt": "2026-12-17",
  "updatedAt": "2026-12-17",
  "readingTime": "9 min",
  "keywords": [
    "OpenAI Skydive",
    "Skydive security risks",
    "ChatGPT computer control",
    "computer use agent security",
    "AI agent governance",
    "block MCP tool calls",
    "indirect prompt injection",
    "MCP gateway"
  ],
  "heroEyebrow": "Computer-use agents",
  "intro": "On December 14, 2026, OpenAI gave ChatGPT the ability to operate a Mac in real time, by voice or text. Skydive could change who can use software and how. It also places an AI agent inside a signed-in session, where it can do whatever the user can do. This article explains what Skydive is, which security problems follow, and where control is possible. The short answer: device and identity controls govern the desktop agent, and a gateway such as Odock governs the model calls and MCP tools of the agents you build and route through it.",
  "keyTakeaways": [
    "Skydive launched on December 14, 2026 for macOS. OpenAI reports tasks finished over 5 times faster than its earlier computer use, with similar accuracy.",
    "The main risk is inherited access: the agent works in a session already signed in to mail, CRM, and consoles, and reads whatever appears on screen.",
    "OpenAI's red team found 31 issues. Of the 24 retested after fixes, 6 still reproduced harm. No public Skydive exploit was found as of December 17.",
    "No LLM or MCP gateway sees Skydive's clicks, Odock included. Device management, identity, and permissions in the target application are the controls for that lane.",
    "For agents you build, Odock can refuse unapproved MCP tools, models, and computer-control tools before execution, cap spend, and record each call by key."
  ],
  "faq": [
    {
      "question": "What is OpenAI Skydive?",
      "answer": "Skydive is a feature of the ChatGPT desktop app for macOS, launched on December 14, 2026. It watches a live video feed of the screen and clicks, types, and navigates applications from spoken or typed instructions, while the user watches and can interrupt."
    },
    {
      "question": "Is Skydive safe for company use?",
      "answer": "Analysts quoted at launch recommend supervised pilots rather than broad rollout. OpenAI runs real-time safety checks and pauses before some actions, but Skydive-specific application rules and action logs are not documented. Limit it to low-risk tasks in a clean session until they are."
    },
    {
      "question": "Can Odock block or monitor Skydive?",
      "answer": "Not Skydive's screen actions. It runs in OpenAI's application and does not pass through a customer gateway according to the documentation we found. Odock governs LLM and MCP calls that are routed through it, such as those from agents you build."
    },
    {
      "question": "How do I block unwanted MCP tools or LLM actions?",
      "answer": "In Odock, grant each virtual API key only the MCP servers and models it needs, set allowed and blocked tools per server, add an approval flow for destructive tools, and use a Flow Studio rule to refuse tool types such as computer control."
    },
    {
      "question": "Is Skydive available in Europe?",
      "answer": "Partly. At launch, ChatGPT Pro users in the European Economic Area, the United Kingdom, and Switzerland were excluded, but Business Premium users had access globally."
    }
  ],
  "relatedSlugs": [
    "mcp-git-server-removed-hardening-who-owns-the-trust-boundary",
    "shadow-ai-2026-how-to-govern-unsanctioned-ai-tool-use",
    "agent-supervision-runtime-oversight-for-enterprise-ai-agents",
    "from-chatbots-to-delegated-work-why-agentic-ai-needs-a-runtime-control-plane"
  ],
  "cta": {
    "title": "Govern the agents you build",
    "description": "Odock decides which models and MCP tools each agent may use, holds risky actions for approval, caps spend, and records every call that passes through it.",
    "primaryLabel": "Talk to the team",
    "primaryHref": "#waitlist-section",
    "secondaryLabel": "Read the docs",
    "secondaryHref": "https://docs.odock.ai/docs/models-and-mcp/mcp-servers/security/"
  },
  "locales": {
    "fr": {
      "category": "Sécurité IA",
      "title": "OpenAI Skydive peut piloter votre Mac : ce que cela change, les risques, et ce que vous pouvez gouverner",
      "seoTitle": "OpenAI Skydive : risques de sécurité et gouvernance des agents IA",
      "description": "OpenAI Skydive permet à ChatGPT de voir et de piloter un Mac en temps réel. Ce que cela change, les risques de sécurité, et quelles actions d'agents, quels appels MCP et quels outils LLM une gateway peut suivre et bloquer.",
      "excerpt": "Skydive transforme une phrase en clics dans toutes les applications où vous êtes connecté. Voici ce qui est nouveau, où se situe le risque et quels contrôles fonctionnent, y compris ceux qu'une gateway ne peut pas fournir.",
      "readingTime": "10 min",
      "keywords": [
        "OpenAI Skydive",
        "risques sécurité Skydive",
        "ChatGPT contrôle ordinateur",
        "sécurité agents IA",
        "gouvernance des agents IA",
        "bloquer outils MCP",
        "injection de prompt indirecte",
        "gateway MCP"
      ],
      "heroEyebrow": "Agents de type computer use",
      "intro": "Le 14 décembre 2026, OpenAI a donné à ChatGPT la capacité de piloter un Mac en temps réel, à la voix ou au clavier. Skydive pourrait changer qui utilise les logiciels, et comment. Il place aussi un agent IA dans une session ouverte, où il peut faire tout ce que l'utilisateur peut faire. Cet article explique ce qu'est Skydive, quels problèmes de sécurité en découlent et où le contrôle est possible. En bref : la gestion des postes et l'identité gouvernent l'agent de bureau, et une gateway comme Odock gouverne les appels de modèle et les outils MCP des agents que vous construisez et faites passer par elle.",
      "keyTakeaways": [
        "Skydive est sorti le 14 décembre 2026 sur macOS. OpenAI annonce des tâches terminées plus de 5 fois plus vite qu'avec son ancienne fonction, pour une précision similaire.",
        "Le risque principal est l'accès hérité : l'agent travaille dans une session déjà connectée à la messagerie, au CRM et aux consoles, et lit tout ce qui s'affiche.",
        "La red team d'OpenAI a relevé 31 problèmes. Sur les 24 retestés après correction, 6 reproduisaient encore le dommage. Aucun exploit public visant Skydive n'a été trouvé au 17 décembre.",
        "Aucune gateway LLM ou MCP ne voit les clics de Skydive, Odock compris. La gestion des postes, l'identité et les permissions de l'application cible sont les contrôles de cette voie.",
        "Pour les agents que vous construisez, Odock peut refuser avant exécution les outils MCP, modèles et outils de contrôle d'ordinateur non approuvés, plafonner les dépenses et enregistrer chaque appel par clé."
      ],
      "faq": [
        {
          "question": "Qu'est-ce qu'OpenAI Skydive ?",
          "answer": "Skydive est une fonction de l'application ChatGPT pour macOS, lancée le 14 décembre 2026. Elle observe un flux vidéo en direct de l'écran et clique, tape et navigue dans les applications à partir d'instructions orales ou écrites, pendant que l'utilisateur surveille et peut interrompre."
        },
        {
          "question": "Skydive est-il sûr en entreprise ?",
          "answer": "Les analystes cités au lancement recommandent des pilotes supervisés plutôt qu'un déploiement large. OpenAI effectue des contrôles en temps réel et marque une pause avant certaines actions, mais les règles par application et les journaux propres à Skydive ne sont pas documentés. Limitez-le à des tâches peu risquées dans une session propre d'ici là."
        },
        {
          "question": "Odock peut-il bloquer ou surveiller Skydive ?",
          "answer": "Pas ses actions à l'écran. Skydive s'exécute dans l'application d'OpenAI et, d'après la documentation que nous avons trouvée, ne passe pas par une gateway client. Odock gouverne les appels LLM et MCP qui le traversent, comme ceux des agents que vous construisez."
        },
        {
          "question": "Comment bloquer des outils MCP ou des actions de LLM non souhaités ?",
          "answer": "Dans Odock, n'accordez à chaque virtual API key que les serveurs MCP et modèles nécessaires, définissez les outils autorisés et bloqués par serveur, ajoutez un flow d'approbation pour les outils destructeurs, et utilisez une règle Flow Studio pour refuser des types d'outils comme le contrôle d'ordinateur."
        },
        {
          "question": "Skydive est-il disponible en Europe ?",
          "answer": "En partie. Au lancement, les utilisateurs de ChatGPT Pro de l'Espace économique européen, du Royaume-Uni et de Suisse étaient exclus, mais les utilisateurs Business Premium y avaient accès partout."
        }
      ],
      "cta": {
        "title": "Gouvernez les agents que vous construisez",
        "description": "Odock décide quels modèles et outils MCP chaque agent peut utiliser, soumet les actions risquées à approbation, plafonne les dépenses et enregistre chaque appel qui le traverse.",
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
## What Skydive is, in facts

OpenAI launched Skydive on December 14, 2026, inside the ChatGPT desktop app for macOS. You speak or type, and it clicks, types, and navigates your real applications while you watch. It can also draw on the screen, for example circling the button you should press.

The technical change is the loop. Earlier computer-use models asked for a screenshot, acted, then asked for another one. Skydive sends [a live video feed of the entire desktop](https://openai.com/index/meet-skydive/), so the model keeps seeing while it acts.

OpenAI's numbers deserve a careful reading:

- **Reaction time:** 17 times faster on the Default tier and 26 times on Fastest, compared with the same model (GPT-6.1 Terra) in the existing ChatGPT computer use feature.
- **Whole tasks:** about 2 minutes instead of 11 on the OSWorld 2.1 benchmark, so a little over 5 times faster.
- **Accuracy:** similar to the same model in the older feature. Skydive is faster, not more reliable.

Access is narrow for now. It covers ChatGPT Pro outside the European Economic Area, the United Kingdom, and Switzerland, plus Business Premium everywhere. A European company with Business Premium seats therefore already has it. Windows is announced without a date. Spending your whole allowance on Skydive gives 5 hours a week on Pro 100 and Business Premium, and [background listening counts](https://help.openai.com/en/articles/20001745-using-skydive-on-your-mac) even when nobody speaks.

## How this could change the way we use computers

For forty years, getting something done on a computer meant knowing which application to open and which menu to use. Skydive points to a different contract: you state the intent, the machine operates the interface, and you supervise. If that holds, four things change.

- **Software without an API becomes automatable.** The old finance client or supplier portal that nobody could integrate only needs a screen.
- **Learning software changes.** Being shown where to click, in your own document, beats a help page.
- **Access widens.** For people who cannot easily use a keyboard and mouse, voice control of any application matters well beyond productivity.
- **Review becomes the bottleneck.** When actions take seconds, the scarce resource is the attention of the person watching.

This is a direction, not a result. There is no independent productivity data three days after launch. Skydive is also not alone: on December 15, Google made [Gemini's computer use on Mac](https://www.macrumors.com/2026/12/15/gemini-mac-computer-use-free/) free in several countries, running in its own virtual display instead of your live desktop. Whichever product wins, security teams should plan for the category.

## The security problems that come with it

### It inherits everything the user can do

A desktop agent works inside a session that is already signed in. It needs no stolen password: mail, CRM, cloud console, and payroll are open. Hansa Iyengar of HFS Research told [Computerworld](https://www.computerworld.com/article/4261810/chatgpts-new-skydive-computer-control-agent-raises-cost-and-privacy-concerns.html) that Skydive "sees everything the employee sees and can do everything the employee can do". To the target application, the agent's click looks like the employee's click.

### The screen becomes an input channel for attackers

Anything displayed can reach the model: an email, a web page, a shared document, a support ticket. Text written to manipulate the agent is called indirect prompt injection, and it has been demonstrated repeatedly against browser agents this year.

OpenAI tested for this. Eighteen red teamers spent about 400 hours on harmful requests and on malicious instructions hidden in benign content, and reported 31 findings. After safeguard updates, 24 were retested: [6 still reproduced harm, 2 partially, and 16 did not](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive). These are adversarial cases selected because they had worked once, so they are not a success rate for everyday attacks. They do show that residual risk exists, and OpenAI says the work continues.

We found no public Skydive exploit as of December 17. Three days is too short to read that as safety.

### Data leaves the device, even if it is not kept

OpenAI says it does not retain screen video or microphone audio and does not train on Skydive app data. It may keep a transcript, a text summary of the screen, and a record of actions [if its safety checks flag a concern](https://openai.com/index/meet-skydive/). Futurum analyst Keith Kirkpatrick puts the remaining issue simply: "not keeping data is different from not sending it". Notifications, direct messages, and customer records on screen are part of the feed.

### Speed outruns supervision

Skydive pauses before "certain actions, like sending a message or permanently deleting files". The full list is not published. Moving the mouse can pause it, but the help center warns that some actions may continue. In April, PocketOS said a coding agent [deleted its database in nine seconds](https://ia.acs.org.au/article/2026/gone-in-9-seconds--ai-agent-deletes-company-database.html) with a credential it had found. That was a different tool and no attacker was involved. The lesson carries over: a human watching is not a control if the action ends before the human reacts.

### Enterprise controls are not documented yet

For its older Computer Use feature, OpenAI documents a force-off setting and [per-application allow and deny rules](https://learn.chatgpt.com/docs/enterprise/managed-configuration). We found no page stating that these cover Skydive, and no documented Skydive action log. Ask OpenAI and test before you rely on them. Personal Pro accounts on work Macs are a separate gap, because workspace settings do not reach them.

## Where control can actually sit

No single product covers a desktop agent, and that includes ours. **Odock does not see or block Skydive's clicks.** Skydive runs in OpenAI's application and talks to OpenAI's service. OpenAI documents a custom gateway for model requests in Codex, but states that [voice sessions use a separate route](https://learn.chatgpt.com/codex/enterprise/connect-to-a-gateway), and nothing we found describes a custom endpoint for Skydive. Be wary of any gateway vendor that claims otherwise.

[![Diagram with two lanes: a desktop agent acting on applications, controlled by device management, identity, and application permissions, and agents you build, whose model and MCP calls pass through Odock before reaching providers and MCP servers](/blog/skydive-two-control-lanes.svg "Two lanes, two sets of controls. The gateway governs the second lane only.")](/blog/skydive-two-control-lanes.svg)

| Layer | What it can do | What it cannot do |
| --- | --- | --- |
| Device management | Deny Screen Recording or Accessibility to the app, or block the app | Explain why the agent acted |
| Identity and target application | Limit what the signed-in user, and so the agent, can reach; require approval in the application | Reliably separate agent clicks from human clicks |
| OpenAI workspace | Assign Premium seats, cap credits | Reach personal accounts |
| LLM and MCP gateway | Govern the model calls and MCP tool calls routed through it | See screen video, voice, or clicks |

The practical strategy follows from the table. Keep desktop agents for supervised, low-risk work. Move repeatable or sensitive work to API and MCP paths, where every action is a structured request you can refuse. OpenAI's own documentation for Computer Use gives similar advice: where an application has a plugin or MCP server, [prefer that structured integration](https://learn.chatgpt.com/docs/computer-use).

## What Odock tracks and blocks on the governed path

On that second lane, a click on an unknown screen becomes a named tool with named arguments, sent by a known key.

### Unwanted tools and MCP calls

An MCP server in Odock is not callable by default: the virtual API key needs an access grant for it. Each server then has its own allowed and blocked tools. A CRM server can expose `search` and `open` to an agent while `delete_record` is refused with `mcp_guardrail_block` before the server receives anything. Semantic filters can also refuse calls whose payload contains configured keywords.

For tools that are legitimate but dangerous, the built-in **MCP external approval gate** flow calls your policy service first. If approval is denied or the service is down, the call does not run.

### Unwanted LLM actions

Teams can also build their own computer-use agents on OpenAI's API by passing a tool of type `computer`. If those calls go through Odock, you can decide which keys may do that. This Flow Studio graph refuses the tool on any key where it is active:

```yaml
version: 1
name: No computer control on this key
on_error: block
phases:
  pre_route:
    nodes:
      - {id: start, type: start}
      - {id: each_tool, type: loop, config: {items: "{{request.body.tools}}", limit: 500}}
      - id: is_computer
        type: if
        config:
          conditions:
            - {left: "{{item.type}}", op: eq, right: computer}
      - id: deny
        type: abort
        config:
          status: 403
          code: flow.computer_use_not_approved
          message: "Computer control is not approved for this key."
      - {id: end, type: end}
    edges:
      - {from: start, to: each_tool}
      - {from: each_tool, to: is_computer, handle: body}
      - {from: is_computer, to: deny, handle: "true"}
      - {from: each_tool, to: end, handle: done}
```

It has a limit worth knowing. It matches that one tool type. An agent that drives a browser through an ordinary function tool needs a rule on the function name, and other providers name their computer tools differently.

### Prompts, spend, and evidence

- **Content:** SafetySec looks for prompt-injection and jailbreak patterns in requests, and redacts secrets and personal data. Start in monitor mode, then enforce. Detection lowers risk and does not remove it, which is why tool rules matter more.
- **Spend:** budgets reserve the estimated cost before each call. An exhausted budget returns `402 budget_exceeded`, so a looping agent stops.
- **Tracking:** usage records show the key, team, model, status, latency, and cost. MCP records add the server, tool, and method.
- **Stop:** revoking one virtual API key cuts off one agent without touching the others. The UK's NCSC asks for exactly this ability to ["pull the plug"](https://www.ncsc.gov.uk/blogs/managing-the-cyber-risk-of-agentic-AI).

## The bypass to plan for

A tool rule on the gateway does not change what a user can do on a web page. If `delete_record` is blocked in MCP but the employee can delete the same record in the CRM interface, a desktop agent in that session can too. Pair every gateway rule with least privilege in the target system. If nobody on the team should delete records, remove the permission there as well.

## A practical plan for the next two weeks

- **Decide who may use it.** Assign Premium seats deliberately, and write one rule on personal accounts on work Macs.
- **Use the device lever.** Skydive needs the macOS Screen Recording and Accessibility permissions. Deny them through device management where it is not approved, and test the result.
- **Pilot in a clean session.** Use a separate macOS user or a test machine, with no production console, payroll, or password manager open.
- **List the tasks people give it.** Repeated tasks are your backlog for governed MCP tools.
- **Put your own agents behind a gateway.** Issue one virtual key per agent, with allowed tools, a budget, and an approval gate for irreversible actions.
- **Rehearse the stop.** Know who revokes which key and who removes which device permission.

Skydive makes a convincing case that computers will be operated by intent. The organizations that benefit first will be those that decided in advance which actions belong on a screen with a human watching, and which belong on a path that can say no.

## Sources

- [OpenAI, Meet Skydive, December 14, 2026](https://openai.com/index/meet-skydive/)
- [OpenAI Help Center, Using Skydive on your Mac](https://help.openai.com/en/articles/20001745-using-skydive-on-your-mac)
- [OpenAI, GPT-6.1 Terra system card, Skydive appendix](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive)
- [OpenAI, Managed configuration](https://learn.chatgpt.com/docs/enterprise/managed-configuration)
- [OpenAI, Connect to a gateway](https://learn.chatgpt.com/codex/enterprise/connect-to-a-gateway)
- [OpenAI, Computer Use documentation](https://learn.chatgpt.com/docs/computer-use)
- [OpenAI, Computer use tool in the API](https://developers.openai.com/api/docs/guides/tools-computer-use)
- [Computerworld, ChatGPT's new Skydive computer-control agent raises cost and privacy concerns, December 16, 2026](https://www.computerworld.com/article/4261810/chatgpts-new-skydive-computer-control-agent-raises-cost-and-privacy-concerns.html)
- [Futurum, Is OpenAI Skydive ready for the enterprise desktop?, December 17, 2026](https://futurumgroup.com/insights/is-openai-skydive-ready-for-the-enterprise-desktop/)
- [MacRumors, Gemini computer use on Mac, December 15, 2026](https://www.macrumors.com/2026/12/15/gemini-mac-computer-use-free/)
- [ACS Information Age, Gone in 9 seconds, May 5, 2026](https://ia.acs.org.au/article/2026/gone-in-9-seconds--ai-agent-deletes-company-database.html)
- [NCSC, Managing the cyber risk of agentic AI](https://www.ncsc.gov.uk/blogs/managing-the-cyber-risk-of-agentic-AI)
- [Odock MCP security](https://docs.odock.ai/docs/models-and-mcp/mcp-servers/security/)
- [Odock Flow Studio building blocks](https://docs.odock.ai/docs/plugins/flow-studio/building-blocks/)

<!-- locale:fr -->
## Skydive en quelques faits

OpenAI a lancé Skydive le 14 décembre 2026, dans l'application ChatGPT pour macOS. Vous parlez ou vous écrivez, et l'agent clique, tape et navigue dans vos vraies applications sous vos yeux. Il peut aussi dessiner à l'écran, par exemple entourer le bouton à utiliser.

Le changement technique tient à la boucle. Les modèles précédents demandaient une capture d'écran, agissaient, puis en demandaient une autre. Skydive envoie [un flux vidéo en direct de tout le bureau](https://openai.com/index/meet-skydive/) : le modèle continue de voir pendant qu'il agit.

Les chiffres d'OpenAI méritent une lecture attentive :

- **Temps de réaction :** 17 fois plus rapide au niveau Default et 26 fois au niveau Fastest, par rapport au même modèle (GPT-6.1 Terra) dans la fonction computer use existante de ChatGPT.
- **Tâches complètes :** environ 2 minutes au lieu de 11 sur le benchmark OSWorld 2.1, soit un peu plus de 5 fois plus rapide.
- **Précision :** similaire à celle du même modèle dans l'ancienne fonction. Skydive est plus rapide, pas plus fiable.

L'accès reste limité. Il concerne ChatGPT Pro hors Espace économique européen, Royaume-Uni et Suisse, ainsi que Business Premium partout dans le monde. Une entreprise européenne équipée de postes Business Premium y a donc déjà accès. Windows est annoncé sans date. En consacrant toute son allocation à Skydive, on obtient 5 heures par semaine avec Pro 100 et Business Premium, et [l'écoute en arrière-plan est décomptée](https://help.openai.com/en/articles/20001745-using-skydive-on-your-mac) même quand personne ne parle.

## Comment notre usage de l'ordinateur pourrait changer

Depuis quarante ans, accomplir une tâche sur ordinateur suppose de savoir quelle application ouvrir et quel menu utiliser. Skydive propose un autre contrat : vous exprimez l'intention, la machine manipule l'interface et vous supervisez. Si cela se confirme, quatre choses changent.

- **Les logiciels sans API deviennent automatisables.** Le vieux client comptable ou le portail fournisseur impossible à intégrer n'a besoin que d'un écran.
- **L'apprentissage des logiciels évolue.** Voir où cliquer, dans son propre document, vaut mieux qu'une page d'aide.
- **L'accès s'élargit.** Pour les personnes qui utilisent difficilement un clavier et une souris, piloter toute application à la voix compte bien au-delà de la productivité.
- **La relecture devient le goulot d'étranglement.** Quand les actions prennent quelques secondes, la ressource rare est l'attention de la personne qui surveille.

C'est une direction, pas un résultat. Trois jours après le lancement, aucune donnée de productivité indépendante n'existe. Skydive n'est pas seul non plus : le 15 décembre, Google a rendu gratuite dans plusieurs pays [la fonction computer use de Gemini sur Mac](https://www.macrumors.com/2026/12/15/gemini-mac-computer-use-free/), qui s'exécute dans un écran virtuel séparé et non sur votre bureau. Quel que soit le gagnant, les équipes sécurité doivent se préparer à la catégorie entière.

## Les problèmes de sécurité associés

### L'agent hérite de tous les droits de l'utilisateur

Un agent de bureau travaille dans une session déjà ouverte. Il n'a besoin d'aucun mot de passe volé : messagerie, CRM, console cloud et paie sont accessibles. Hansa Iyengar, de HFS Research, explique à [Computerworld](https://www.computerworld.com/article/4261810/chatgpts-new-skydive-computer-control-agent-raises-cost-and-privacy-concerns.html) que Skydive voit tout ce que voit l'employé et peut faire tout ce que l'employé peut faire. Pour l'application cible, le clic de l'agent ressemble à celui de l'employé.

### L'écran devient un canal d'entrée pour les attaquants

Tout ce qui s'affiche peut atteindre le modèle : un email, une page web, un document partagé, un ticket de support. Un texte rédigé pour manipuler l'agent constitue une injection de prompt indirecte, et cette technique a été démontrée à plusieurs reprises cette année contre des agents de navigation.

OpenAI a testé ce risque. Dix-huit red teamers ont consacré environ 400 heures à des demandes nuisibles et à des instructions malveillantes cachées dans du contenu anodin, pour 31 constats. Après mise à jour des protections, 24 ont été retestés : [6 reproduisaient encore le dommage, 2 partiellement et 16 non](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive). Ce sont des cas adverses retenus parce qu'ils avaient déjà fonctionné, et non un taux de réussite des attaques courantes. Ils montrent qu'un risque résiduel existe, et OpenAI indique que le travail continue.

Nous n'avons trouvé aucun exploit public visant Skydive au 17 décembre. Trois jours ne suffisent pas pour y voir une preuve de sûreté.

### Les données quittent le poste, même si elles ne sont pas conservées

OpenAI déclare ne pas conserver la vidéo de l'écran ni l'audio du micro, et ne pas entraîner ses modèles sur les données de l'application Skydive. L'entreprise peut garder une transcription, un résumé textuel de l'écran et un relevé des actions [si ses contrôles de sécurité signalent un problème](https://openai.com/index/meet-skydive/). Keith Kirkpatrick, analyste chez Futurum, résume ce qui reste en suspens : ne pas conserver une donnée n'est pas la même chose que ne pas l'envoyer. Notifications, messages privés et fiches clients affichés font partie du flux.

### La vitesse dépasse la supervision

Skydive marque une pause avant certaines actions, comme l'envoi d'un message ou la suppression définitive de fichiers. La liste complète n'est pas publiée. Bouger la souris peut le mettre en pause, mais le centre d'aide prévient que certaines actions peuvent se poursuivre. En avril, PocketOS a déclaré qu'un agent de code avait [supprimé sa base de données en neuf secondes](https://ia.acs.org.au/article/2026/gone-in-9-seconds--ai-agent-deletes-company-database.html) avec un identifiant qu'il avait trouvé. L'outil était différent et aucun attaquant n'était impliqué. La leçon reste valable : un humain qui regarde n'est pas un contrôle si l'action se termine avant sa réaction.

### Les contrôles d'entreprise ne sont pas encore documentés

Pour son ancienne fonction Computer Use, OpenAI documente un réglage de désactivation forcée et [des règles d'autorisation et de refus par application](https://learn.chatgpt.com/docs/enterprise/managed-configuration). Nous n'avons trouvé aucune page indiquant qu'ils couvrent Skydive, ni de journal d'actions documenté pour Skydive. Interrogez OpenAI et testez avant de vous y fier. Les comptes Pro personnels sur les Mac professionnels sont une autre faille, car les réglages du workspace ne les atteignent pas.

## Où le contrôle peut réellement se placer

Aucun produit ne couvre à lui seul un agent de bureau, le nôtre compris. **Odock ne voit pas et ne bloque pas les clics de Skydive.** Skydive s'exécute dans l'application d'OpenAI et communique avec le service d'OpenAI. OpenAI documente une gateway personnalisée pour les requêtes de modèle de Codex, mais précise que [les sessions vocales empruntent une route distincte](https://learn.chatgpt.com/codex/enterprise/connect-to-a-gateway), et rien de ce que nous avons trouvé ne décrit un endpoint personnalisé pour Skydive. Méfiez-vous d'un éditeur de gateway qui affirmerait le contraire.

[![Schéma à deux voies : un agent de bureau qui agit sur des applications, contrôlé par la gestion des postes, l'identité et les permissions applicatives, et les agents que vous construisez, dont les appels de modèle et MCP passent par Odock avant d'atteindre les fournisseurs et les serveurs MCP](/blog/skydive-two-control-lanes-fr.svg "Deux voies, deux jeux de contrôles. La gateway ne gouverne que la seconde.")](/blog/skydive-two-control-lanes-fr.svg)

| Couche | Ce qu'elle peut faire | Ce qu'elle ne peut pas faire |
| --- | --- | --- |
| Gestion des postes | Refuser l'enregistrement de l'écran ou l'accessibilité à l'application, ou la bloquer | Expliquer pourquoi l'agent a agi |
| Identité et application cible | Limiter ce que l'utilisateur connecté, donc l'agent, peut atteindre ; exiger une approbation dans l'application | Distinguer de façon fiable les clics de l'agent et ceux de l'humain |
| Workspace OpenAI | Attribuer les postes Premium, plafonner les crédits | Atteindre les comptes personnels |
| Gateway LLM et MCP | Gouverner les appels de modèle et d'outils MCP qui la traversent | Voir la vidéo de l'écran, la voix ou les clics |

La stratégie découle du tableau. Réservez les agents de bureau au travail supervisé et peu risqué. Déplacez le travail répétitif ou sensible vers des chemins API et MCP, où chaque action est une requête structurée que vous pouvez refuser. La documentation d'OpenAI sur Computer Use va dans le même sens : quand une application dispose d'un plugin ou d'un serveur MCP, [mieux vaut préférer cette intégration structurée](https://learn.chatgpt.com/docs/computer-use).

## Ce qu'Odock suit et bloque sur le chemin gouverné

Sur cette seconde voie, un clic sur un écran inconnu devient un outil nommé, avec des arguments nommés, envoyé par une clé connue.

### Outils et appels MCP non souhaités

Dans Odock, un serveur MCP n'est pas appelable par défaut : la virtual API key doit avoir reçu un accès. Chaque serveur possède ensuite ses outils autorisés et bloqués. Un serveur CRM peut exposer `search` et `open` à un agent, tandis que `delete_record` est refusé avec `mcp_guardrail_block` avant que le serveur ne reçoive quoi que ce soit. Des filtres sémantiques peuvent aussi refuser les appels dont le contenu comporte des mots-clés configurés.

Pour les outils légitimes mais dangereux, le flow intégré **MCP external approval gate** consulte d'abord votre service de politique. Si l'approbation est refusée ou si le service est indisponible, l'appel n'est pas exécuté.

### Actions de LLM non souhaitées

Les équipes peuvent aussi construire leurs propres agents de type computer use avec l'API d'OpenAI, en passant un outil de type `computer`. Si ces appels traversent Odock, vous décidez quelles clés y ont droit. Ce graphe Flow Studio refuse l'outil sur toute clé où il est actif :

```yaml
version: 1
name: No computer control on this key
on_error: block
phases:
  pre_route:
    nodes:
      - {id: start, type: start}
      - {id: each_tool, type: loop, config: {items: "{{request.body.tools}}", limit: 500}}
      - id: is_computer
        type: if
        config:
          conditions:
            - {left: "{{item.type}}", op: eq, right: computer}
      - id: deny
        type: abort
        config:
          status: 403
          code: flow.computer_use_not_approved
          message: "Computer control is not approved for this key."
      - {id: end, type: end}
    edges:
      - {from: start, to: each_tool}
      - {from: each_tool, to: is_computer, handle: body}
      - {from: is_computer, to: deny, handle: "true"}
      - {from: each_tool, to: end, handle: done}
```

Sa limite est importante. La règle reconnaît ce seul type d'outil. Un agent qui pilote un navigateur par une fonction ordinaire exige une règle sur le nom de la fonction, et les autres fournisseurs nomment leurs outils autrement.

### Prompts, dépenses et preuves

- **Contenu :** SafetySec recherche les motifs d'injection de prompt et de jailbreak dans les requêtes, et masque secrets et données personnelles. Commencez en mode observation, puis appliquez. La détection réduit le risque sans le supprimer, d'où l'importance des règles d'outils.
- **Dépenses :** les budgets réservent le coût estimé avant chaque appel. Un budget épuisé renvoie `402 budget_exceeded`, ce qui arrête un agent en boucle.
- **Suivi :** les usage records indiquent la clé, l'équipe, le modèle, le statut, la latence et le coût. Les enregistrements MCP ajoutent le serveur, l'outil et la méthode.
- **Arrêt :** révoquer une virtual API key coupe un agent sans toucher aux autres. Le NCSC britannique demande justement de pouvoir ["débrancher la prise"](https://www.ncsc.gov.uk/blogs/managing-the-cyber-risk-of-agentic-AI).

## Le contournement à prévoir

Une règle d'outil sur la gateway ne change rien à ce qu'un utilisateur peut faire sur une page web. Si `delete_record` est bloqué en MCP mais que l'employé peut supprimer la même fiche dans l'interface du CRM, un agent de bureau dans cette session le peut aussi. Associez chaque règle de gateway au moindre privilège dans le système cible. Si personne dans l'équipe ne doit supprimer de fiches, retirez aussi la permission à cet endroit.

## Un plan concret pour les deux prochaines semaines

- **Décidez qui peut l'utiliser.** Attribuez les postes Premium de façon délibérée, et rédigez une règle sur les comptes personnels sur les Mac professionnels.
- **Utilisez le levier du poste.** Skydive a besoin des permissions macOS d'enregistrement de l'écran et d'accessibilité. Refusez-les par la gestion des postes là où il n'est pas approuvé, et testez le résultat.
- **Pilotez dans une session propre.** Utilisez un compte macOS séparé ou une machine de test, sans console de production, paie ni gestionnaire de mots de passe ouverts.
- **Listez les tâches qu'on lui confie.** Les tâches répétées forment votre backlog d'outils MCP gouvernés.
- **Placez vos propres agents derrière une gateway.** Une virtual key par agent, des outils autorisés, un budget et une approbation pour les actions irréversibles.
- **Répétez l'arrêt.** Sachez qui révoque quelle clé et qui retire quelle permission sur le poste.

Skydive montre de façon convaincante que les ordinateurs seront pilotés par l'intention. Les premières organisations à en profiter seront celles qui auront décidé à l'avance quelles actions relèvent d'un écran surveillé par un humain, et lesquelles relèvent d'un chemin capable de dire non.

## Sources

- [OpenAI, Meet Skydive, 14 décembre 2026](https://openai.com/index/meet-skydive/)
- [Centre d'aide OpenAI, Using Skydive on your Mac](https://help.openai.com/en/articles/20001745-using-skydive-on-your-mac)
- [OpenAI, system card de GPT-6.1 Terra, annexe Skydive](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive)
- [OpenAI, Managed configuration](https://learn.chatgpt.com/docs/enterprise/managed-configuration)
- [OpenAI, Connect to a gateway](https://learn.chatgpt.com/codex/enterprise/connect-to-a-gateway)
- [OpenAI, documentation Computer Use](https://learn.chatgpt.com/docs/computer-use)
- [OpenAI, outil computer use dans l'API](https://developers.openai.com/api/docs/guides/tools-computer-use)
- [Computerworld, ChatGPT's new Skydive computer-control agent raises cost and privacy concerns, 16 décembre 2026](https://www.computerworld.com/article/4261810/chatgpts-new-skydive-computer-control-agent-raises-cost-and-privacy-concerns.html)
- [Futurum, Is OpenAI Skydive ready for the enterprise desktop?, 17 décembre 2026](https://futurumgroup.com/insights/is-openai-skydive-ready-for-the-enterprise-desktop/)
- [MacRumors, Gemini computer use sur Mac, 15 décembre 2026](https://www.macrumors.com/2026/12/15/gemini-mac-computer-use-free/)
- [ACS Information Age, Gone in 9 seconds, 5 mai 2026](https://ia.acs.org.au/article/2026/gone-in-9-seconds--ai-agent-deletes-company-database.html)
- [NCSC, Managing the cyber risk of agentic AI](https://www.ncsc.gov.uk/blogs/managing-the-cyber-risk-of-agentic-AI)
- [Odock, sécurité MCP](https://docs.odock.ai/docs/models-and-mcp/mcp-servers/security/)
- [Odock, blocs de Flow Studio](https://docs.odock.ai/docs/plugins/flow-studio/building-blocks/)
