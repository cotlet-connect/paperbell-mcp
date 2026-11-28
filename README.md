# Paperbell API integration and MCP server: connect Paperbell to ChatGPT, Claude and any AI agent

**Paperbell API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your Paperbell account.** Paperbell has no official MCP server and no ChatGPT or Claude app, and no public API we could find; its help center describes a Zapier integration with three events (checked 27 Nov 2026). Cotlet.dev connects your own signed-in Paperbell account to any AI agent, so you ask in plain words and the AI helps you check unsigned contracts, find clients with unused sessions, chase intake forms, follow up after discovery calls and summarise client notes.

## What you can ask

> List clients with sessions left in their package and the date of the last appointment, so I can nudge the ones who have not booked.

> Which new clients have not completed the intake form before their first session? Draft a reminder for each. Send after my OK.

> List clients who bought a package but have not signed the contract, with the package and purchase date.

> Put every new client and purchase this month in a sheet with name, email, package and amount, without Zapier.

> Summarise the notes and appointments of this client in one page before our next session.

## What coaches who run their practice in Paperbell: one to one packages, group programs and discovery calls ask their AI to do in Paperbell

From coaches who run their practice in Paperbell: one to one packages, group programs and discovery calls' posts on Reddit, forums, review sites and the Paperbell help center (checked 27 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Clients with unused sessions | "List clients with sessions left in their package and the date of the last appointment, so I can nudge the ones who have not booked." | Weekly |
| Intake forms not filled in | "Which new clients have not completed the intake form before their first session? Draft a reminder for each. Send after my OK." | Daily |
| Unsigned contracts | "List clients who bought a package but have not signed the contract, with the package and purchase date." | Daily |
| New clients into my email list or sheet | "Put every new client and purchase this month in a sheet with name, email, package and amount, without Zapier." | Your own endpoint, called from a sheet or n8n |
| Session notes and client record | "Summarise the notes and appointments of this client in one page before our next session." | When you ask |
| Packages and prices review | "List my packages with price, number of sessions and how many I sold in the last 90 days, and which ones never sold." | When you ask |
| Group sessions attendance | "For my next group session, list who booked, who paid and who is missing the intake form." | When you ask |
| Follow up after a discovery session | "List people who booked a discovery session in the last 14 days and did not buy a package, and draft a follow-up for each." | Weekly |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## Paperbell API

Paperbell has no public API we could find; its help center describes a Zapier integration with the events new client, new purchase and new appointment (checked 27 Nov 2026). With Cotlet.dev you build your own Paperbell API: show your AI agent a job once in your signed-in Paperbell account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/paperbell

Endpoints you can build in a few minutes (none of them exists until you build it):

- `clients-with-unused-sessions`: Clients with sessions left and the date of the last appointment
- `unsigned-contracts`: Clients who bought a package and have not signed the contract
- `new-clients-and-purchases`: New clients and purchases for a period with the package and the amount
- `client-reminders`: Send a reminder about an intake form or a contract after your OK

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/clients-with-unused-sessions`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its Paperbell tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"paperbell":{"command":"uvx","args":["paperbell-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t paperbell-mcp .
docker run -i --rm -e COTLET_API_KEY paperbell-mcp
```

Tools: `paperbell_guide`, `paperbell_status`, `paperbell_open`, `paperbell_read`, `paperbell_click`, `paperbell_type`, `paperbell_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install paperbell-mcp        # or run it once: uvx paperbell-mcp connect
paperbell-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 paperbell_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 paperbell_agent.py status    # is Paperbell ready in your Cotlet.dev account
python3 paperbell_agent.py guide     # Paperbell screens and sign-in link
python3 paperbell_agent.py read      # open Paperbell, read the page, close the browser
python3 paperbell_agent.py tools     # list Cotlet.dev tools
python3 paperbell_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in Paperbell

These are real jobs Paperbell users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Paperbell account.

### Clients and sessions

#### How do I see which Paperbell clients still have sessions left in their package and have not booked?

Yes. Paperbell shows sessions left on each client's record, one client at a time. With Cotlet, ChatGPT or Claude goes through your signed-in Paperbell Clients page and lists everyone with sessions left and the date of their last appointment. It changes nothing.

Ask your agent: "List my Paperbell clients with sessions left in their package and the date of their last appointment, so I can nudge the ones who have not booked."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to post the nudge list in Slack.

#### Can AI summarise a client's notes and appointments in Paperbell on one page before our next session?

Yes. With Cotlet, ChatGPT or Claude opens one client in your signed-in Paperbell account, reads their appointments and notes and writes a one-page summary for you. It only reads, so nothing changes in Paperbell.

Ask your agent: "Open this client in Paperbell, read their appointments and notes and write a one-page summary for our next session."

#### How do I follow up with people who booked a discovery session in Paperbell but did not buy a package?

Yes. With Cotlet, your agent lists the people in your signed-in Paperbell account who booked a discovery session in the last 14 days and bought no package, then drafts a follow-up for each. Nothing is sent until you say yes.

Ask your agent: "List people who booked a Paperbell discovery session in the last 14 days and bought no package, and draft a follow-up for each."

As an API endpoint: Yes. Save the list as an endpoint in Cotlet and call it every week from n8n, Make or Zapier to get the follow-up drafts by email.

### Forms and contracts

#### How do I find new Paperbell clients who have not filled in the intake form before their first session?

Yes. With Cotlet, ChatGPT or Claude checks the new clients in your signed-in Paperbell account, lists who has not completed the intake form before the first session and drafts a reminder for each. Nothing is sent until you say yes.

Ask your agent: "Which new Paperbell clients have not completed the intake form before their first session? Draft a reminder for each and do not send."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to get the list of clients missing a form.

#### How do I see which Paperbell clients bought a package but have not signed the contract?

Yes. With Cotlet, ChatGPT or Claude reads the contracts in your signed-in Paperbell account and lists each client who bought a package and has not signed, with the package and the purchase date. It changes nothing.

Ask your agent: "List Paperbell clients who bought a package but have not signed the contract, with the package name and purchase date."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to email you the unsigned list.

### Packages and group sessions

#### Can AI review my Paperbell packages and tell me which ones sold and which never did?

Yes. With Cotlet, ChatGPT or Claude reads the Packages page and your purchases in your signed-in Paperbell account and lists each package with its price, number of sessions and sales in the last 90 days. It marks the ones that never sold.

Ask your agent: "List my Paperbell packages with price, number of sessions and how many I sold in the last 90 days, and mark the ones that never sold."

As an API endpoint: Yes. Save the review as an endpoint in Cotlet and call it on the first of each month from n8n, Make or a script.

#### How do I check who is booked, who has paid and who is missing the intake form for my next Paperbell group session?

Yes. With Cotlet, ChatGPT or Claude opens your next group session in your signed-in Paperbell account and lists who booked, who has paid and who is missing the intake form. It only reads, so nothing changes.

Ask your agent: "For my next Paperbell group session, list who booked, who paid and who is still missing the intake form."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it the day before each group session from n8n, Make or Zapier.

### Sheets and email lists

#### How do I get new Paperbell clients and purchases into my email list or a Google Sheet without Zapier?

Yes. Paperbell sends new clients and purchases to other tools only through Zapier. With Cotlet, your agent reads the Clients and purchases in your signed-in Paperbell account and adds each one to your Google Sheet with name, email, package and amount. Nothing is added until you say yes.

Ask your agent: "Put every new Paperbell client and purchase this month in my Google Sheet with name, email, package and amount. Show me the rows first."

As an API endpoint: Yes. Save the read as an endpoint in Cotlet that returns new clients and purchases as JSON, and call it monthly from n8n, Make or a script to fill the sheet.

## Questions from Paperbell users

**Does Paperbell have an API?**

Paperbell has no public API we could find; its help center describes a Zapier integration with the events new client, new purchase and new appointment (checked 27 Nov 2026). With Cotlet.dev you build your own Paperbell API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/paperbell

**How do I connect Paperbell to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to Paperbell once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no Paperbell API key.

**Is there a way to use Claude with Paperbell?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own Paperbell account.

**Is there a Paperbell MCP server?**

Paperbell has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own Paperbell account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Does Paperbell have an API or MCP server I can use for my coaching business?**

Paperbell has no official MCP server and no public API we could find. Its help center describes a Zapier integration with three events (checked 27 Nov 2026). Cotlet.dev works in your Paperbell coach account in a browser, with no key.

**Can ChatGPT or Claude read my Paperbell clients and contracts?**

Yes, through your own browser session in Paperbell. It reads Clients, Contracts, Intake forms and Appointments. Reminders and changes wait for your approval.

## Find it on

- [Paperbell on Cotlet.dev](https://cotlet.dev/integrations/mcp/paperbell?utm_source=github&utm_medium=readme&utm_campaign=paperbell&utm_content=find)
- [PyPI package paperbell-mcp](https://pypi.org/project/paperbell-mcp/)
- [Odel](https://odel.app/modules/cotlet/paperbell)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/paperbell/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [HotSchedules MCP](https://github.com/cotlet-connect/hotschedules-mcp)
- [Homebase MCP](https://github.com/cotlet-connect/homebase-mcp)
- [Sling MCP](https://github.com/cotlet-connect/sling-mcp)
- [Tanda MCP](https://github.com/cotlet-connect/tanda-mcp)
- [Rotaready MCP](https://github.com/cotlet-connect/rotaready-mcp)
- [Clover MCP](https://github.com/cotlet-connect/clover-mcp)
- [Epos Now MCP](https://github.com/cotlet-connect/eposnow-mcp)
- [SpotOn MCP](https://github.com/cotlet-connect/spoton-mcp)
- [Olo MCP](https://github.com/cotlet-connect/olo-mcp)
- [SevenRooms MCP](https://github.com/cotlet-connect/sevenrooms-mcp)
- [MaidCentral MCP](https://github.com/cotlet-connect/maidcentral-mcp)
- [Launch27 MCP](https://github.com/cotlet-connect/launch27-mcp)
- [WinTeam MCP](https://github.com/cotlet-connect/winteam-mcp)
- [CleanTelligent MCP](https://github.com/cotlet-connect/cleantelligent-mcp)
- [Clean Smarts MCP](https://github.com/cotlet-connect/cleansmarts-mcp)
- [CleanerPlanner MCP](https://github.com/cotlet-connect/cleanerplanner-mcp)
- [Squeegee MCP](https://github.com/cotlet-connect/squeegee-mcp)
- [MoeGo MCP](https://github.com/cotlet-connect/moego-mcp)
- [Gingr MCP](https://github.com/cotlet-connect/gingr-mcp)
- [PawFinity MCP](https://github.com/cotlet-connect/pawfinity-mcp)
- [Groomer.io MCP](https://github.com/cotlet-connect/groomerio-mcp)
- [PetExec MCP](https://github.com/cotlet-connect/petexec-mcp)
- [Revelation Pets MCP](https://github.com/cotlet-connect/revelationpets-mcp)
- [Kennel Connection MCP](https://github.com/cotlet-connect/kennelconnection-mcp)
- [ProPet MCP](https://github.com/cotlet-connect/propet-mcp)
- [PetLinx MCP](https://github.com/cotlet-connect/petlinx-mcp)
- [Taplink MCP](https://github.com/cotlet-connect/taplink-mcp)
- [Ko-fi MCP](https://github.com/cotlet-connect/kofi-mcp)
- [CoachAccountable MCP](https://github.com/cotlet-connect/coachaccountable-mcp)
- [Kartra MCP](https://github.com/cotlet-connect/kartra-mcp)
- [WebinarJam MCP](https://github.com/cotlet-connect/webinarjam-mcp)
- [Crowdcast MCP](https://github.com/cotlet-connect/crowdcast-mcp)
- [Maven MCP](https://github.com/cotlet-connect/maven-mcp)
- [Heartbeat MCP](https://github.com/cotlet-connect/heartbeat-mcp)
- [Demio MCP](https://github.com/cotlet-connect/demio-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/paperbell?utm_source=github&utm_medium=readme&utm_campaign=paperbell

Start free: https://cotlet.dev/signup?app=paperbell&utm_source=github&utm_medium=readme&utm_campaign=paperbell
