# robots.txt templates for AI crawlers

Ready robots.txt groups for GPTBot, ClaudeBot, PerplexityBot and five other AI agents, plus a CSV that says what each one is used for.

Maintained by the team at [Staila](https://staila.app/ai-visibility-checker?utm_source=github&utm_medium=repo&utm_campaign=staila).

## Pick a template

| File | AI search | AI training |
|---|---|---|
| [robots-search-only.txt](robots-search-only.txt) | allowed | blocked |
| [robots-allow-all-ai.txt](robots-allow-all-ai.txt) | allowed | allowed |
| [robots-block-all-ai.txt](robots-block-all-ai.txt) | blocked | blocked |

Copy the groups into the robots.txt at the root of your site. Keep the rules you already have for other crawlers. These files only name AI agents, so Googlebot and Bingbot follow your existing rules.

One thing to check before you paste. An agent with its own group ignores the `User-agent: *` group. If that group closes folders such as /cart or /admin, repeat those Disallow lines inside the AI groups too.

## The eight AI agents

| User agent | Operator | Used for |
|---|---|---|
| GPTBot | OpenAI | Collects training data |
| OAI-SearchBot | OpenAI | Finds pages for ChatGPT search |
| ChatGPT-User | OpenAI | Opens a page when a user asks ChatGPT about it |
| ClaudeBot | Anthropic | Collects training data |
| Claude-SearchBot | Anthropic | Finds pages for Claude's search results |
| PerplexityBot | Perplexity | Builds the index Perplexity answers from |
| Google-Extended | Google | A robots.txt rule that tells Google whether Gemini may use your content. Google still crawls with Googlebot |
| CCBot | Common Crawl | Builds an open web dataset that many models train on |

The same table is in [ai-crawlers.csv](ai-crawlers.csv).

## Should I block GPTBot?

It depends on what you want.

Blocking the training crawlers (GPTBot, ClaudeBot, CCBot, Google-Extended) keeps your content out of future training sets. It does not remove you from AI search.

Blocking the search agents (OAI-SearchBot, Claude-SearchBot, PerplexityBot, ChatGPT-User) means assistants cannot read or cite your pages when they answer. Most businesses that want to be recommended allow at least the search agents.

## Allowed in robots.txt and still blocked?

Many CDNs and hosts block AI bots by default or with one switch, before robots.txt matters. A 403, a 429 or a challenge page for a bot means the CDN or firewall turns it away. A noindex tag can also keep a page out.

The free [AI crawler checker](https://staila.app/ai-crawler-checker?utm_source=github&utm_medium=repo&utm_campaign=staila) reads your robots.txt, requests your home page with each user agent and looks for noindex. No sign-up. It sends the requests from its own server, so a CDN that checks bot IP addresses can answer the real bots differently.

## Next steps

- Add a map of your key pages with the [llms.txt generator](https://staila.app/llms-txt-generator?utm_source=github&utm_medium=repo&utm_campaign=staila). Support across assistants is still limited.
- See whether ChatGPT, Gemini and Claude name your brand with the [AI visibility check](https://staila.app/ai-visibility-checker?utm_source=github&utm_medium=repo&utm_campaign=staila).

## How rules are applied

Under RFC 9309 a group named for the bot wins over `User-agent: *`, and the longest matching path decides.

Found a wrong or missing agent? Open an issue.

## License

CC BY 4.0
