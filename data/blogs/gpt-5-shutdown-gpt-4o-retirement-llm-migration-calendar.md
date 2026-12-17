---
{
  "slug": "gpt-5-shutdown-gpt-4o-retirement-llm-migration-calendar",
  "category": "LLM Operations",
  "title": "GPT-5 Is Gone and GPT-4o Is Next: A Migration Calendar for the Winter 2026 Model Shutdowns",
  "seoTitle": "GPT-5 Shutdown and GPT-4o Retirement: Migration Calendar",
  "description": "GPT-5 shut down on December 11, 2026, and GPT-4o and GPT-4.1 follow on January 14, 2027. Dates, replacement costs, API changes that break a rename, and a plan to migrate through one gateway.",
  "excerpt": "One vendor returns an error, another quietly answers with a different model, and a third price doubles on New Year's Day. Here are the dates, the cost of each default replacement, and a plan that fits before January 14.",
  "publishedAt": "2026-12-17",
  "updatedAt": "2026-12-17",
  "readingTime": "7 min",
  "keywords": [
    "GPT-5 shutdown",
    "GPT-4o retirement",
    "GPT-4.1 deprecation",
    "LLM model migration",
    "Gemini 2.5 Pro deprecation",
    "LLM pricing December 2026",
    "LLM gateway routing",
    "model deprecation calendar"
  ],
  "heroEyebrow": "Model lifecycle",
  "intro": "GPT-5, o3, and their variants shut down on December 11, 2026. GPT-4o and GPT-4.1 follow on January 14, 2027, and Claude Opus 4.5 on January 22. Gemini 2.5 Pro already answers with a different model. If your applications call any of these by name, you need to know who calls them, what the replacement costs, and what breaks beyond the name. This article gives the calendar, a cost comparison, the API changes to check, and a migration plan that fits before mid-January.",
  "keyTakeaways": [
    "GPT-4o, GPT-4o mini, GPT-4.1, and GPT-4.1 mini shut down on January 14, 2027. OpenAI suggests GPT-6 Luna for all four.",
    "Shutdowns fail differently: Anthropic returns a 404, while Google reroutes Gemini 2.5 Pro to Gemini 3.8 Flash at that model's price, which doubles on January 1, 2027.",
    "On an illustrative workload, the default move from GPT-5 mini to GPT-6.1 Terra costs 3.2 times more, and GPT-4o to GPT-6 Luna costs 96% less. Both need evaluation.",
    "Renaming is not enough: several GPT-6 models require the Responses API for tool calls and refuse temperature when reasoning is on.",
    "A gateway shows who still calls a retiring model and lets you switch it in one record. Failover on 5xx and timeouts does not catch a 404."
  ],
  "faq": [
    {
      "question": "When does GPT-4o shut down in the API?",
      "answer": "OpenAI lists January 14, 2027 for gpt-4o, gpt-4o-mini, gpt-4.1, and gpt-4.1-mini, with gpt-6-luna as the suggested replacement. Some specialized GPT-4o audio and transcription variants have their own dates."
    },
    {
      "question": "What replaces GPT-5?",
      "answer": "OpenAI's deprecation page lists GPT-6.2 Sol for GPT-5, GPT-6.1 Terra for GPT-5 mini, and GPT-6 Luna for GPT-5 nano. GPT-5 shut down on December 11, 2026."
    },
    {
      "question": "What happens to Gemini 2.5 Pro requests?",
      "answer": "Google routes them automatically to Gemini 3.8 Flash and bills them at that model's rates. Requests keep working, so check output quality and cost rather than waiting for an error."
    },
    {
      "question": "Will gateway failover handle a retired model?",
      "answer": "Not necessarily. In Odock, default failover triggers are 5xx errors and timeouts, so a 404 from a retired model does not trigger it unless the policy uses the any trigger. Updating the model record before the date is the safer migration."
    },
    {
      "question": "Can I just change the model name?",
      "answer": "Often not. Several GPT-6 models require the Responses API for tool calling and refuse parameters such as temperature when reasoning is enabled. Test tool calls and parameters before switching."
    }
  ],
  "relatedSlugs": [
    "the-great-model-churn-of-2026-why-model-agnostic-routing-matters",
    "how-to-ship-new-llm-models-without-breaking-production",
    "how-to-design-multi-provider-llm-routing-and-failover",
    "how-to-control-llm-costs-with-virtual-api-keys-budgets-and-quotas"
  ],
  "cta": {
    "title": "Migrate models in one place",
    "description": "Odock shows which keys still call a retiring model, lets you switch it without touching every application, and caps the cost of the replacement.",
    "primaryLabel": "Talk to the team",
    "primaryHref": "#waitlist-section",
    "secondaryLabel": "Read the docs",
    "secondaryHref": "https://docs.odock.ai/docs/management/routing/"
  },
  "locales": {
    "fr": {
      "category": "Opérations LLM",
      "title": "GPT-5 est arrêté, GPT-4o est le prochain : calendrier de migration des modèles de l'hiver 2026",
      "seoTitle": "Arrêt de GPT-5 et de GPT-4o : calendrier de migration",
      "description": "GPT-5 s'est arrêté le 11 décembre 2026, GPT-4o et GPT-4.1 suivent le 14 janvier 2027. Dates, coût des remplaçants, changements d'API qui empêchent un simple renommage, et plan de migration par une seule gateway.",
      "excerpt": "Un fournisseur renvoie une erreur, un autre répond discrètement avec un modèle différent, et un prix double au Nouvel An. Voici les dates, le coût de chaque remplaçant par défaut et un plan qui tient avant le 14 janvier.",
      "readingTime": "8 min",
      "keywords": [
        "arrêt GPT-5",
        "fin de GPT-4o",
        "dépréciation GPT-4.1",
        "migration modèle LLM",
        "Gemini 2.5 Pro déprécié",
        "prix LLM décembre 2026",
        "routage gateway LLM",
        "calendrier dépréciation modèles"
      ],
      "heroEyebrow": "Cycle de vie des modèles",
      "intro": "GPT-5, o3 et leurs variantes se sont arrêtés le 11 décembre 2026. GPT-4o et GPT-4.1 suivent le 14 janvier 2027, et Claude Opus 4.5 le 22 janvier. Gemini 2.5 Pro répond déjà avec un autre modèle. Si vos applications appellent l'un d'eux par son nom, vous devez savoir qui les appelle, combien coûte le remplaçant et ce qui casse au-delà du nom. Cet article donne le calendrier, une comparaison de coûts, les changements d'API à vérifier et un plan de migration qui tient avant la mi-janvier.",
      "keyTakeaways": [
        "GPT-4o, GPT-4o mini, GPT-4.1 et GPT-4.1 mini s'arrêtent le 14 janvier 2027. OpenAI propose GPT-6 Luna pour les quatre.",
        "Les arrêts échouent différemment : Anthropic renvoie une 404, tandis que Google dirige Gemini 2.5 Pro vers Gemini 3.8 Flash au prix de ce modèle, qui double le 1er janvier 2027.",
        "Sur une charge illustrative, le passage par défaut de GPT-5 mini à GPT-6.1 Terra coûte 3,2 fois plus, et celui de GPT-4o à GPT-6 Luna 96 % de moins. Les deux exigent une évaluation.",
        "Renommer ne suffit pas : plusieurs modèles GPT-6 exigent l'API Responses pour les appels d'outils et refusent temperature quand le raisonnement est actif.",
        "Une gateway montre qui appelle encore un modèle en fin de vie et permet de le changer dans une seule fiche. Un failover sur 5xx et timeout n'attrape pas une 404."
      ],
      "faq": [
        {
          "question": "Quand GPT-4o s'arrête-t-il dans l'API ?",
          "answer": "OpenAI indique le 14 janvier 2027 pour gpt-4o, gpt-4o-mini, gpt-4.1 et gpt-4.1-mini, avec gpt-6-luna comme remplaçant proposé. Certaines variantes audio et de transcription de GPT-4o ont leurs propres dates."
        },
        {
          "question": "Qu'est-ce qui remplace GPT-5 ?",
          "answer": "La page de dépréciation d'OpenAI indique GPT-6.2 Sol pour GPT-5, GPT-6.1 Terra pour GPT-5 mini et GPT-6 Luna pour GPT-5 nano. GPT-5 s'est arrêté le 11 décembre 2026."
        },
        {
          "question": "Que deviennent les requêtes vers Gemini 2.5 Pro ?",
          "answer": "Google les dirige automatiquement vers Gemini 3.8 Flash et les facture au tarif de ce modèle. Elles continuent de fonctionner : vérifiez la qualité et le coût plutôt que d'attendre une erreur."
        },
        {
          "question": "Le failover d'une gateway gère-t-il un modèle retiré ?",
          "answer": "Pas forcément. Dans Odock, les déclencheurs par défaut sont les erreurs 5xx et les timeouts : une 404 ne déclenche rien, sauf si la politique utilise le déclencheur any. Mettre à jour la fiche du modèle avant la date est plus sûr."
        },
        {
          "question": "Suffit-il de changer le nom du modèle ?",
          "answer": "Souvent non. Plusieurs modèles GPT-6 exigent l'API Responses pour les appels d'outils et refusent des paramètres comme temperature quand le raisonnement est actif. Testez outils et paramètres avant de basculer."
        }
      ],
      "cta": {
        "title": "Migrez vos modèles à un seul endroit",
        "description": "Odock montre quelles clés appellent encore un modèle en fin de vie, permet de le changer sans toucher chaque application et plafonne le coût du remplaçant.",
        "primaryLabel": "Parler à l'équipe",
        "primaryHref": "#waitlist-section",
        "secondaryLabel": "Lire la documentation",
        "secondaryHref": "https://docs.odock.ai/docs/management/routing/"
      }
    }
  }
}
---
<!-- locale:en -->
## The calendar

These dates come from the vendors' own deprecation pages, read on December 17, 2026.

| Date | Model | Vendor's replacement | What happens to calls |
| --- | --- | --- | --- |
| November 30, 2026 | Claude Sonnet 4.5 | Claude Sonnet 5.5 | Fail with a 404 |
| December 1, 2026 | Gemini 2.5 Pro | Gemini 3.8 Flash | Rerouted, billed at the new model's rates |
| December 11, 2026 | GPT-5, GPT-5 pro, o3, o3-pro | GPT-6.2 Sol | Shut down |
| December 11, 2026 | GPT-5 mini | GPT-6.1 Terra | Shut down |
| December 11, 2026 | GPT-5 nano | GPT-6 Luna | Shut down |
| January 14, 2027 | GPT-4o, GPT-4o mini, GPT-4.1, GPT-4.1 mini | GPT-6 Luna | Shut down |
| January 22, 2027 | Claude Opus 4.5 | Claude Opus 5.5 | Fail with a 404 |

Sources: [OpenAI](https://developers.openai.com/api/docs/deprecations), [Anthropic](https://platform.claude.com/docs/en/about-claude/model-deprecations), [Google](https://aistudio.google.com/docs/deprecations). Anthropic's dates apply to its own platform; cloud resellers set their own.

[![Timeline of model shutdowns from November 30, 2026 to January 22, 2027, showing Claude Sonnet 4.5, Gemini 2.5 Pro, the GPT-5 family, the Gemini 3.8 Flash price increase, GPT-4o and GPT-4.1, and Claude Opus 4.5](/blog/winter-2026-model-shutdown-timeline.svg "Eight weeks of shutdowns, reroutes, and one price change.")](/blog/winter-2026-model-shutdown-timeline.svg)

If you have one task this week, search your code, configuration, and prompt tools for `gpt-4o` and `gpt-4.1`. January 14 is the first date that still leaves time to act, and it falls just after the holidays.

## A shutdown can fail in three ways

### The loud way: an error

Anthropic documents it precisely: once a model is retired, the Messages API [returns a 404](https://platform.claude.com/docs/en/about-claude/model-deprecations). This hurts, but you know within minutes.

### The quiet way: another model answers

Google does something different. Requests to `gemini-2.5-pro` [automatically route to Gemini 3.8 Flash](https://aistudio.google.com/docs/deprecations) and are billed at that model's rates. Nothing breaks. Your output, latency, and bill change, and no alert fires. If your evaluation suite ran against the old model, it no longer describes production.

### The slow way: the price moves

Gemini 3.8 Flash costs $0.75 per million input tokens and $3.75 per million output tokens through December 31, 2026. On January 1, 2027, [both prices double](https://aistudio.google.com/docs/pricing). A team rerouted on December 1 gets one month at the low price, then a step up it never chose.

## The replacement can cost three times more, or 96% less

The vendor's suggested replacement is a starting point, not a cost decision. Take a workload of 1 billion input tokens and 150 million output tokens a month, with no caching and identical token counts:

| Move | Before | After | Change |
| --- | --- | --- | --- |
| GPT-5 mini to GPT-6.1 Terra | $550 | $1,750 | 3.2 times more |
| GPT-5 to GPT-6.2 Sol | $2,750 | $3,500 | 27% more |
| GPT-4o to GPT-6 Luna | $4,000 | $175 | 96% less |
| Gemini 2.5 Pro to 3.8 Flash, December | $2,750 | $1,313 | 52% less |
| Gemini 2.5 Pro to 3.8 Flash, from January | $2,750 | $2,625 | 5% less |

This is our own arithmetic, for illustration. Current prices come from [OpenAI](https://developers.openai.com/api/docs/pricing) and [Google](https://aistudio.google.com/docs/pricing). Prices for GPT-5, GPT-5 mini, and Gemini 2.5 Pro come from a [third-party price log](https://aitokencost.dev/ai-api-price-changes/). Real bills will differ, because newer models may reason longer and produce more output.

Two lines deserve attention. Teams that chose GPT-5 mini to save money get the steepest increase if they follow the default. Teams leaving GPT-4o get a much cheaper model with no promise that it does the same job. Both cases call for an evaluation, for opposite reasons.

## Changing the name is not enough

OpenAI's [deployment checklist](https://developers.openai.com/api/docs/guides/deployment-checklist) lists two changes that break a simple find and replace:

- **Tool calling moved.** GPT-6.2 Sol and GPT-6.1 Terra require the Responses API for tool calls. GPT-6 Luna supports function calling in Chat Completions only with `reasoning_effort: "none"`.
- **Sampling parameters are refused.** When reasoning effort is not `none`, you must remove `temperature`, `top_p`, and `top_logprobs`.

An agent that calls tools through Chat Completions and sets `temperature: 0.2` therefore fails twice after a rename. That describes a lot of code written for GPT-4o.

## What a gateway changes, and what it does not

Model names spread. They end up in services, notebooks, prompt tools, and customer configurations. The problem is less the migration itself than finding and changing forty places at once. This is where [routing traffic through one gateway](/blog/the-great-model-churn-of-2026-why-model-agnostic-routing-matters/) pays off.

### Find who still calls the old model

Every request through Odock leaves a usage record with the key, team, model, and cost. Filter by `gpt-4o` over the last 30 days and you have your migration list, with an owner for each line. It beats searching through code, because it shows what actually runs.

### Change the model in one place

Applications send the Odock model name, and the model record behind it points to the provider's model. Name it for the job, such as `support-summary`, and the next shutdown becomes an update to one record instead of a release in every service.

### Test on one key first

Activate a Flow Studio flow on a single virtual API key, use **Route Model** to send its traffic to the candidate, and compare cost, latency, and errors in the usage records. Judge answer quality with your own evaluations, which a gateway does not replace.

### Set failover for the right error

This detail catches people. Odock's [default failover triggers](https://docs.odock.ai/docs/usage/unified-multi-model-endpoint-call/) are `5xx` and `timeout`. A retired model that returns a 404 is neither, so the default policy will not move to the next candidate. You can set the trigger to `any`, at the price of also retrying requests that are simply wrong. We suggest treating failover as a safety net for the shutdown date, and the model record as the actual migration.

### Put a ceiling on the surprise

Set a budget per team or key before you switch. Odock reserves the estimated cost before each call and returns `402 budget_exceeded` when the window is spent. A model that is three times more expensive then shows up as a decision to make, not as an invoice.

### Three limits to know

- **Aliases do not translate APIs.** Moving tool calls from Chat Completions to Responses is work in your application. Odock exposes `/v1/responses`, but it does not rewrite your agent loop. A flow can remove a refused field such as `temperature` as a temporary fix.
- **Reroutes upstream are invisible in the name.** If Google answers a `gemini-2.5-pro` call with another model, the gateway still sees the name you requested.
- **Prices need upkeep.** Cost is computed from the price set on the model record. Update it when the vendor changes rates, or your budgets will be calculated on last month's price. January 1 is the next date for Gemini 3.8 Flash.

## A plan that fits before January 14

- **This week:** export usage by model and key. List every caller of GPT-4o, GPT-4.1, Claude Opus 4.5, and Gemini 2.5 Pro.
- **Before the holidays:** pick two candidates per workload, the vendor's suggestion and one cheaper or from another provider. Check tool calling and parameters first, since that is where requests fail outright.
- **First week of January:** run your evaluations, then move one key per workload. Update the Gemini 3.8 Flash price on January 1.
- **By January 11:** switch the model records, and keep three days of margin.
- **After January 14:** search usage records for leftover errors, and add the next dates to the calendar. OpenAI already lists April 1, 2027 for `gpt-5.3-codex`.

Models now have a lifespan closer to a certificate than to a database. Teams that treat them this way, with an inventory, an owner, an expiry date, and one place to rotate them, will find next winter much less interesting.

## Sources

- [OpenAI, API deprecations](https://developers.openai.com/api/docs/deprecations)
- [OpenAI, API pricing](https://developers.openai.com/api/docs/pricing)
- [OpenAI, Deployment checklist](https://developers.openai.com/api/docs/guides/deployment-checklist)
- [Anthropic, Model deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations)
- [Google, Gemini API deprecations](https://aistudio.google.com/docs/deprecations)
- [Google, Gemini API pricing](https://aistudio.google.com/docs/pricing)
- [AI Token Cost, AI API price changes](https://aitokencost.dev/ai-api-price-changes/)
- [Odock routing strategies](https://docs.odock.ai/docs/management/routing/routing-strategies/)
- [Odock unified endpoint and failover triggers](https://docs.odock.ai/docs/usage/unified-multi-model-endpoint-call/)
- [Odock usage records](https://docs.odock.ai/docs/observability/usage-records/)

<!-- locale:fr -->
## Le calendrier

Ces dates proviennent des pages de dépréciation des fournisseurs, consultées le 17 décembre 2026.

| Date | Modèle | Remplaçant proposé | Ce que deviennent les appels |
| --- | --- | --- | --- |
| 30 novembre 2026 | Claude Sonnet 4.5 | Claude Sonnet 5.5 | Échec avec une erreur 404 |
| 1er décembre 2026 | Gemini 2.5 Pro | Gemini 3.8 Flash | Redirigés, facturés au tarif du nouveau modèle |
| 11 décembre 2026 | GPT-5, GPT-5 pro, o3, o3-pro | GPT-6.2 Sol | Arrêt |
| 11 décembre 2026 | GPT-5 mini | GPT-6.1 Terra | Arrêt |
| 11 décembre 2026 | GPT-5 nano | GPT-6 Luna | Arrêt |
| 14 janvier 2027 | GPT-4o, GPT-4o mini, GPT-4.1, GPT-4.1 mini | GPT-6 Luna | Arrêt |
| 22 janvier 2027 | Claude Opus 4.5 | Claude Opus 5.5 | Échec avec une erreur 404 |

Sources : [OpenAI](https://developers.openai.com/api/docs/deprecations), [Anthropic](https://platform.claude.com/docs/en/about-claude/model-deprecations), [Google](https://aistudio.google.com/docs/deprecations). Les dates d'Anthropic valent pour sa propre plateforme ; les revendeurs cloud fixent les leurs.

[![Chronologie des arrêts de modèles du 30 novembre 2026 au 22 janvier 2027 : Claude Sonnet 4.5, Gemini 2.5 Pro, la famille GPT-5, la hausse de prix de Gemini 3.8 Flash, GPT-4o et GPT-4.1, puis Claude Opus 4.5](/blog/winter-2026-model-shutdown-timeline-fr.svg "Huit semaines d'arrêts, de redirections et un changement de prix.")](/blog/winter-2026-model-shutdown-timeline-fr.svg)

Si vous n'avez qu'une tâche cette semaine, cherchez `gpt-4o` et `gpt-4.1` dans votre code, vos configurations et vos outils de prompts. Le 14 janvier est la première échéance qui laisse encore du temps, et elle tombe juste après les fêtes.

## Un arrêt peut échouer de trois façons

### La façon bruyante : une erreur

Anthropic le documente précisément : une fois le modèle retiré, l'API Messages [renvoie une erreur 404](https://platform.claude.com/docs/en/about-claude/model-deprecations). C'est pénible, mais vous le savez en quelques minutes.

### La façon silencieuse : un autre modèle répond

Google procède autrement. Les requêtes vers `gemini-2.5-pro` sont [automatiquement dirigées vers Gemini 3.8 Flash](https://aistudio.google.com/docs/deprecations) et facturées au tarif de ce modèle. Rien ne casse. Vos réponses, votre latence et votre facture changent, sans aucune alerte. Si vos évaluations portaient sur l'ancien modèle, elles ne décrivent plus la production.

### La façon lente : le prix bouge

Gemini 3.8 Flash coûte 0,75 $ par million de tokens en entrée et 3,75 $ en sortie jusqu'au 31 décembre 2026. Le 1er janvier 2027, [les deux prix doublent](https://aistudio.google.com/docs/pricing). Une équipe redirigée le 1er décembre profite d'un mois au tarif bas, puis d'une hausse qu'elle n'a pas choisie.

## Le remplaçant peut coûter trois fois plus, ou 96 % de moins

Le remplaçant suggéré par le fournisseur est un point de départ, pas une décision de coût. Prenons une charge de 1 milliard de tokens en entrée et 150 millions en sortie par mois, sans cache et à nombre de tokens identique :

| Migration | Avant | Après | Écart |
| --- | --- | --- | --- |
| GPT-5 mini vers GPT-6.1 Terra | 550 $ | 1 750 $ | 3,2 fois plus |
| GPT-5 vers GPT-6.2 Sol | 2 750 $ | 3 500 $ | 27 % de plus |
| GPT-4o vers GPT-6 Luna | 4 000 $ | 175 $ | 96 % de moins |
| Gemini 2.5 Pro vers 3.8 Flash, décembre | 2 750 $ | 1 313 $ | 52 % de moins |
| Gemini 2.5 Pro vers 3.8 Flash, dès janvier | 2 750 $ | 2 625 $ | 5 % de moins |

Ce calcul est le nôtre, à titre d'illustration. Les prix actuels viennent d'[OpenAI](https://developers.openai.com/api/docs/pricing) et de [Google](https://aistudio.google.com/docs/pricing). Ceux de GPT-5, GPT-5 mini et Gemini 2.5 Pro viennent d'un [relevé de prix tiers](https://aitokencost.dev/ai-api-price-changes/). Les factures réelles différeront, car les modèles récents peuvent raisonner plus longtemps et produire davantage de tokens.

Deux lignes méritent l'attention. Les équipes qui avaient choisi GPT-5 mini pour économiser subissent la plus forte hausse si elles suivent le choix par défaut. Celles qui quittent GPT-4o obtiennent un modèle bien moins cher, sans promesse qu'il fasse le même travail. Les deux cas exigent une évaluation, pour des raisons opposées.

## Changer le nom ne suffit pas

La [liste de contrôle de déploiement](https://developers.openai.com/api/docs/guides/deployment-checklist) d'OpenAI mentionne deux changements qui mettent en échec un simple rechercher-remplacer :

- **L'appel d'outils a changé de place.** GPT-6.2 Sol et GPT-6.1 Terra exigent l'API Responses pour les appels d'outils. GPT-6 Luna n'accepte l'appel de fonctions dans Chat Completions qu'avec `reasoning_effort: "none"`.
- **Les paramètres d'échantillonnage sont refusés.** Quand l'effort de raisonnement n'est pas `none`, il faut retirer `temperature`, `top_p` et `top_logprobs`.

Un agent qui appelle des outils par Chat Completions avec `temperature: 0.2` échoue donc deux fois après un renommage. Beaucoup de code écrit pour GPT-4o correspond à cette description.

## Ce qu'une gateway change, et ce qu'elle ne change pas

Les noms de modèles se dispersent. On les retrouve dans des services, des notebooks, des outils de prompts et des configurations clients. La difficulté tient moins à la migration qu'au fait de trouver et de modifier quarante endroits à la fois. C'est là que [faire passer le trafic par une seule gateway](/fr/blog/the-great-model-churn-of-2026-why-model-agnostic-routing-matters/) devient rentable.

### Trouver qui appelle encore l'ancien modèle

Chaque requête qui traverse Odock laisse un usage record avec la clé, l'équipe, le modèle et le coût. Filtrez sur `gpt-4o` sur les 30 derniers jours et vous obtenez votre liste de migration, avec un responsable par ligne. C'est plus fiable qu'une recherche dans le code, car on y voit ce qui s'exécute vraiment.

### Changer le modèle à un seul endroit

Les applications envoient le nom du modèle dans Odock, et la fiche correspondante pointe vers le modèle du fournisseur. Nommez-le selon l'usage, par exemple `support-summary`, et le prochain arrêt devient la mise à jour d'une fiche plutôt qu'une livraison dans chaque service.

### Tester d'abord sur une clé

Activez un flow Flow Studio sur une seule virtual API key, utilisez **Route Model** pour envoyer son trafic vers le candidat, et comparez coût, latence et erreurs dans les usage records. Jugez la qualité des réponses avec vos propres évaluations, qu'une gateway ne remplace pas.

### Régler le failover sur la bonne erreur

Ce détail piège souvent. Les [déclencheurs de failover par défaut](https://docs.odock.ai/docs/usage/unified-multi-model-endpoint-call/) d'Odock sont `5xx` et `timeout`. Un modèle retiré qui renvoie une 404 n'entre dans aucun des deux cas : la politique par défaut ne passera pas au candidat suivant. Vous pouvez choisir le déclencheur `any`, au prix de nouvelles tentatives sur des requêtes simplement erronées. Nous conseillons de voir le failover comme un filet de sécurité pour le jour de l'arrêt, et la fiche du modèle comme la vraie migration.

### Plafonner la surprise

Fixez un budget par équipe ou par clé avant de basculer. Odock réserve le coût estimé avant chaque appel et renvoie `402 budget_exceeded` quand la fenêtre est consommée. Un modèle trois fois plus cher apparaît alors comme une décision à prendre, et non comme une facture.

### Trois limites à connaître

- **Un alias ne traduit pas les API.** Déplacer les appels d'outils de Chat Completions vers Responses demande un travail dans votre application. Odock expose `/v1/responses`, mais ne réécrit pas la boucle de votre agent. Un flow peut retirer un champ refusé, comme `temperature`, à titre provisoire.
- **Les redirections en amont ne se voient pas dans le nom.** Si Google répond à un appel `gemini-2.5-pro` avec un autre modèle, la gateway voit toujours le nom demandé.
- **Les prix demandent de l'entretien.** Le coût est calculé à partir du prix inscrit sur la fiche du modèle. Mettez-le à jour quand le fournisseur change ses tarifs, sinon vos budgets reposeront sur le prix du mois précédent. Le 1er janvier est la prochaine date pour Gemini 3.8 Flash.

## Un plan qui tient avant le 14 janvier

- **Cette semaine :** exportez l'usage par modèle et par clé. Listez chaque appelant de GPT-4o, GPT-4.1, Claude Opus 4.5 et Gemini 2.5 Pro.
- **Avant les fêtes :** choisissez deux candidats par charge, celui du fournisseur et un autre moins cher ou d'un autre fournisseur. Vérifiez d'abord les appels d'outils et les paramètres, car c'est là que les requêtes échouent franchement.
- **Première semaine de janvier :** lancez vos évaluations, puis basculez une clé par charge. Mettez à jour le prix de Gemini 3.8 Flash le 1er janvier.
- **Avant le 11 janvier :** modifiez les fiches de modèles, en gardant trois jours de marge.
- **Après le 14 janvier :** cherchez les erreurs restantes dans les usage records, et ajoutez les prochaines dates au calendrier. OpenAI annonce déjà le 1er avril 2027 pour `gpt-5.3-codex`.

Un modèle a désormais une durée de vie plus proche de celle d'un certificat que de celle d'une base de données. Les équipes qui le traitent ainsi, avec un inventaire, un responsable, une date d'expiration et un seul endroit où le remplacer, vivront un hiver prochain bien plus calme.

## Sources

- [OpenAI, dépréciations de l'API](https://developers.openai.com/api/docs/deprecations)
- [OpenAI, tarifs de l'API](https://developers.openai.com/api/docs/pricing)
- [OpenAI, Deployment checklist](https://developers.openai.com/api/docs/guides/deployment-checklist)
- [Anthropic, Model deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations)
- [Google, dépréciations de l'API Gemini](https://aistudio.google.com/docs/deprecations)
- [Google, tarifs de l'API Gemini](https://aistudio.google.com/docs/pricing)
- [AI Token Cost, AI API price changes](https://aitokencost.dev/ai-api-price-changes/)
- [Odock, stratégies de routage](https://docs.odock.ai/docs/management/routing/routing-strategies/)
- [Odock, endpoint unifié et déclencheurs de failover](https://docs.odock.ai/docs/usage/unified-multi-model-endpoint-call/)
- [Odock, usage records](https://docs.odock.ai/docs/observability/usage-records/)
