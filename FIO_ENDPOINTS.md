# FIO API endpoints — the read (GET) surface

Two separate FIO APIs on two hosts, with two different keys. Both specs are public and
were pulled 2026-12-17. This file lists **GET only**; the POST/PUT endpoints on both hosts
are mostly uploads (the FIO client/extension pushing data) and must not be used by tools.

| Host | Spec | Auth | GETs |
|---|---|---|---|
| `rest.fnar.net` | https://doc.fnar.net/api.json (Swagger 2.0, "FIO API 2.0") | header `Authorization: <REST key>` | 137 |
| `api.fnar.net` | https://api.fnar.net/swagger/v1/swagger.json (OpenAPI 3, "FIOAPI v1") | header `Authorization: FIOAPIKey <Swagger key>` | 109 |

Key column meanings:
- **none** — public, no key of any kind.
- **REST key** — the FIO REST key in `Authorization: <key>` (the same header the Material Board uses).
- **Swagger key** — `Authorization: FIOAPIKey <key>`.
- **apikey (query)** — the spec marks it public but it rejects a bare request (tested 400):
  pass `?apikey=<key>&username=<user>` (REST key) / `?apikey=<key>&username=<user>` (Swagger key).
  These are your own data / your group's.

Counts — rest: 75 no key, 57 REST key, 5 apikey query.
api: 66 no key, 1 no key with `?planet=`, 12 apikey query, 30 Swagger key.

Notes:
- `api.fnar.net/planet/{PlanetIdentifier}` takes optional query flags:
  `include_resources`, `include_workforce_fees`, `include_cogc_programs`,
  `include_population_reports`, `include_celestial_bodies`.
  (Population reports — up to 52 weeks of happiness / unemployment / needs — come back with
  `include_population_reports=true`.) `api.fnar.net/csv/planetreports?planet={id}` is the
  same data as CSV, no key.
- `api.fnar.net/planet/search` is a POST but public (planet filter search).
- The two hosts serve different shapes for the same name: `rest.fnar.net/planet/{id}` has
  ProductionFees / COGCVotes / COGCUpkeep / COGCPrograms / COGCProgramStatus;
  `api.fnar.net/planet/{id}` has PopulationReports, WorkforceFees, COGCPrograms with votes,
  COGCUpkeeps. Tested: both 200 without a key.

## rest.fnar.net — GETs (137)

| GET | Key | Returns |
|---|---|---|
| `/admin` | REST key | Check if the user is an administrator |
| `/admin/allusers` | REST key | Retrieves a list of all usernames provided data from chat messages |
| `/admin/requestdata` | REST key | Retrieves request data statistics for this run instance |
| `/admin/usercount` | REST key | Retrieves a count of all usernames provided data from chat messages |
| `/admin/{UserName}` | REST key | Checks if the UserName provided exists |
| `/auth` | REST key | Determines if the user is authenticated |
| `/auth/group/{GroupId}` | none | Retrieves group by GroupId |
| `/auth/groups` | REST key | Retrieves all groups owned by the current user |
| `/auth/permissions` | REST key | Retrieves all permission allowances |
| `/auth/visibility` | REST key | Retrieves all allowances given to the user |
| `/auth/visibility/{PermissionType}` | REST key | Retrieves all users where we have the permissionType specified given to us |
| `/building/allbuildings` | none | Gets a list of all buildings (WorldReactorData). |
| `/building/{BuildingTicker}` | none | Retrieve a payload describing the specified BuildingTicker |
| `/chat/display/pretty/{ChannelDescription}` | none | Retrieves the last 300 messages of the provided ChannelDescription in a 'pretty' (textual) format |
| `/chat/display/{ChannelDescription}` | none | Retrieves the last 300 messages of the provided ChannelDescription |
| `/chat/list` | none | Retrieves a list of searchable channel names and their corresponding ChannelIds |
| `/company/code/{CompanyCode}` | REST key | Retrieves company data by CompanyCode |
| `/company/name/{CompanyName}` | REST key | Retrieves company data by CompanyName |
| `/contract/allcontracts` | REST key | Retrieves most recent 100 contracts for the current user |
| `/contract/allcontracts/{UserName}` | REST key | Retrieves most recent 100 contracts for the given UserName |
| `/contract/concerns` | REST key | Retrieves contracts which can be extended or are within 1 day of ending |
| `/contract/concerns/{UserName}` | REST key | Retrieves concerning contracts for the given UserName |
| `/contract/loans` | REST key | Retrieves loan contracts for the current user |
| `/contract/loans/{UserName}` | REST key | Retrieves loan contracts for the given UserName |
| `/contract/shipments` | REST key | Retrieves information on the location of your shipments |
| `/contract/taco` | REST key | Retrieves taco statistics for EatTacos88 |
| `/csv/bids` | none | Price bid information |
| `/csv/buildingcosts` | none | Building cost information |
| `/csv/buildingrecipes` | none | Building recipe information |
| `/csv/buildings` | none | Building information |
| `/csv/buildingworkforces` | none | Building workforce information |
| `/csv/burnrate` | apikey + username (query) | A specified user's burnrate |
| `/csv/cxos` | apikey + username (query) | A specified user's CXOS trades |
| `/csv/cxpc/{Ticker}` | none (400 — broken?) | CXPC data for a given ticker |
| `/csv/infrastructure/allinfos` | none | All infrastructure infos |
| `/csv/infrastructure/allreports` | none | All infrastructure reports |
| `/csv/infrastructure/infos/{Planet}` | none | Infrastructure infos for a given planet |
| `/csv/infrastructure/report/{Planet}` | none | Infrastructure report for a given planet |
| `/csv/inventory` | apikey + username (query) | A specified user's inventory |
| `/csv/localmarket/buy/{Planet}` | none | All buy ads on a given planet's LM |
| `/csv/localmarket/sell/{Planet}` | none | All sell ads on a given planet's LM |
| `/csv/localmarket/ship/{Planet}` | none | All shipping ads on a given planet's LM |
| `/csv/materials` | none | Material information |
| `/csv/orders` | none | Price order information |
| `/csv/planetdetail` | none | Detailed planet information |
| `/csv/planetproductionfees` | none | Planet production fee information |
| `/csv/planetresources` | none | Planet resource information |
| `/csv/planets` | none | Planet information |
| `/csv/prices` | none | Full price information |
| `/csv/prices/condensed` | none | Price information (condensed horizontally) |
| `/csv/recipeinputs` | none | Recipe input information |
| `/csv/recipeoutputs` | none | Recipe output information |
| `/csv/sites` | apikey + username (query) | A specified user's sites |
| `/csv/systemlinks` | none | System links |
| `/csv/systemplanets` | none | System planet information |
| `/csv/systems` | none | System information |
| `/csv/workforce` | apikey + username (query) | A specified user's workforce information |
| `/cxos/{UserName}` | REST key | Retrieves CXOS data for provided username.  See FIORest source for payload definition |
| `/exchange/all` | none | Retrieves summarized information of all exchange data |
| `/exchange/cxpc/{ExchangeTicker}` | none | Retrieves exchange price chart data for the given ticker |
| `/exchange/cxpc/{ExchangeTicker}/{TimeStamp}` | none | Retrieves exchange price chart data for the given ticker |
| `/exchange/full` | none | Retrieves all the exchange data, including order info |
| `/exchange/orders/{CompanyCode}` | none | Retrieves a provided company code's orders on all exchanges |
| `/exchange/orders/{CompanyCode}/{ExchangeCode}` | none | Retrieves a provided company code's orders on all exchanges |
| `/exchange/station` | none | Retrieves all exchange station data |
| `/exchange/{ExchangeTicker}` | none | Retrieves Exchange data for the provided ExchangeTicker |
| `/global/comexexchanges` | none | Retrieves COMEX_EXCHANGE_LIST data |
| `/global/countries` | none | Retrieves COUNTRY_REGISTRY_COUNTRIES data |
| `/global/simulationdata` | none | Retrieves SIMULATION_DATA data |
| `/global/workforceneeds` | none | Retrieves workforce needs |
| `/infrastructure/{PlanetOrInfrastructureId}` | none | Retrieves infrastucture payload for the given PlanetOrInfrastructureId |
| `/localmarket/company/{Company}` | none | Retrieves all ads found by specified Company |
| `/localmarket/planet/{Planet}` | none | Retrieves LocalMarket data for provided Planet |
| `/localmarket/planet/{Planet}/{Type}` | none | Retrieves LocalMarket data for provided Planet and specified type |
| `/localmarket/shipping/destination/{DestinationPlanet}` | none | Retrieves shipping LocalMarket data for the provided Planet where the drop-off location is DestinationPlanet |
| `/localmarket/shipping/source/{SourcePlanet}` | none | Retrieves shipping LocalMarket data for the provided Planet where the pick-up location is SourcePlanet |
| `/localmarket/{LocalMarketId}` | none | Retrieves LocalMarket data for the provided LocalMarketId |
| `/material/allmaterials` | none | Retrieves all materials.  See FIORest source for payload definition |
| `/material/category/{CategoryName}` | none | Retrieves all materials that belong to the provided CategoryName. See FIORest source for payload definition |
| `/material/{MaterialTicker}` | none | Retrieves an individual material by Ticker.  See FIORest source for payload definition |
| `/planet/allplanets` | none | Retrieves a list of all planets (minimal payload) |
| `/planet/allplanets/full` | none | Retrieves all planet data for all planets |
| `/planet/sites/{Planet}` | none | Retrieves the planet sites payload.  See FIORest for payload definition |
| `/planet/sitescount/{Planet}` | none | Retrieves the number of planet sites for the provided Planet |
| `/planet/{Planet}` | none | Retrieves planet payload.  See FIORest for payload definition |
| `/production/planets/{UserName}` | REST key | Retrieve all the planets where production lines are present for the provided UserName |
| `/production/{UserName}` | REST key | Retrieve all production lines for provided UserName |
| `/production/{UserName}/{Planet}` | REST key | Retrieve production line for the given UserName on the specified Planet |
| `/rain/buildingcosts` | none | Retrieves all building cost data (normalized) |
| `/rain/buildingrecipes` | none | Retrieves all building recipe data (normalized) |
| `/rain/buildings` | none | Retrieves all building data |
| `/rain/buildingworkforces` | none | Retrieves all building workforce data (normalized) |
| `/rain/materials` | none | Retrieves all material data |
| `/rain/planetresources` | none | Retrieves all planet resource data (normalized) |
| `/rain/prices` | none | Retrieves all CX price data |
| `/rain/recipeinputs` | none | Retrieves all recipe input data (normalized) |
| `/rain/recipeoutputs` | none | Retrieves all recipe output data (normalized) |
| `/rain/userliquid/{UserName}` | REST key | Retrieves liquid asset data for the given UserName |
| `/rain/userplanetbuildingreclaimables/{UserName}` | REST key | Retrieves planet building reclaimables for the given UserName |
| `/rain/userplanetbuildings/{UserName}` | REST key | Retrieves planet buildings for the given UserName |
| `/rain/userplanetproduction/{UserName}` | REST key | Retrieves planet production for the given UserName |
| `/rain/userplanetproductioninput/{UserName}` | REST key | Retrieves planet production inputs for the given UserName |
| `/rain/userplanetproductionoutput/{UserName}` | REST key | Retrieves planet production outputs for the given UserName |
| `/rain/userplanets/{UserName}` | REST key | Retrieves planets for the given UserName |
| `/rain/userplanetworkforce/{UserName}` | REST key | Retrieves planet production workforces for the given UserName |
| `/rain/userstorage/{UserName}` | REST key | Retrieves planet production workforces for the given UserName |
| `/recipes/allrecipes` | REST key | Retrieve all recipes |
| `/recipes/{Ticker}` | none | Retrieves the recipes for a given ticker |
| `/ship/flights/{UserName}` | REST key | Retrieves ship flight data |
| `/ship/ships/fuel/{UserName}` | REST key | Retrieves ship fuel store data |
| `/ship/ships/{UserName}` | REST key | Retrieves ship data |
| `/sites/planets/{UserName}` | REST key | Retrieves list of planets user has site data for |
| `/sites/warehouses/{UserName}` | REST key | Retrieves all warehouse sites the user has |
| `/sites/{UserName}` | REST key | Retrieves site data |
| `/sites/{UserName}/{Planet}` | REST key | Retrieves list of planets user has site data for |
| `/storage/planets/{UserName}` | REST key | Retrieves list of Planets where storage data exists for UserName |
| `/storage/{UserName}` | REST key | Retrieves storage data |
| `/storage/{UserName}/{StorageDescription}` | REST key | Retrieves list of Planets where storage data exists for UserName |
| `/systemstars` | REST key | Retrieves system star data |
| `/systemstars/jumpcount/{Source}/{Destination}` | REST key | Retrieves jump count from source to destination specified |
| `/systemstars/jumproute/{Source}/{Destination}` | REST key | Retrieves jump route from source to destination specified |
| `/systemstars/star/{Star}` | none | Retrieves SYSTEM_STAR data provided a Star definition |
| `/systemstars/worldsectors` | REST key | Retrieves world sector data |
| `/user/allusers` | REST key | Retrieves all FIO users |
| `/user/{UserName}` | REST key | Retrieves userdata for specified UserName |
| `/usersettings/burnrate/{UserName}` | REST key | Retrieves BurnRateSettings for the specified user |
| `/usersettings/burnrate/{UserName}/{PlanetNaturalId}` | REST key | Retrivies BurnRateSettings for the specified user on the specified planet |
| `/usersettings/general` | REST key | Currently unused.  Will be used in the future |
| `/usersettings/general/{UserName}` | REST key | Currently unused.  Will be used in the future |
| `/version/download` | none | Retrieves latest FIOUI setup executable |
| `/version/extension/download` | none | Redirects you to to the FIO Chrome Extension page |
| `/version/extension/script` | none | Retrieves the latest version of the FIO uploader script |
| `/version/latest` | none | Retrieves latest version number of the FIOUI |
| `/version/releasenotes` | none | Retrieves latest version release notes of the FIOUI as an rtf file |
| `/workforce/planets/{UserName}` | REST key | Retrieves list of planets where the specified user has Workforce data |
| `/workforce/{UserName}` | REST key | Retrieves workforce data for the specified user |
| `/workforce/{UserName}/{Planet}` | REST key | Retrieves workforce data for the specified usernaem and planet |

## api.fnar.net — GETs (109)

| GET | Key | Returns |
|---|---|---|
| `/admin` | Swagger key | Checks to see if the current user is an administrator |
| `/admin/isuser/{UserName}` | Swagger key | Checks to see if the provided username is a user |
| `/apexuser` | none | Retrieves user(s) that match the provided user string. (If not present, retrieves all users) |
| `/auth` | Swagger key | Checks to see if you are logged in |
| `/auth/anonymousdatacollection` | Swagger key | Retrieves whether anonymous data collection is enabled. |
| `/auth/discord` | Swagger key | Gets the discord name for the user |
| `/auth/listapikeys` | Swagger key | Retrieves all APIKeys for the logged in user |
| `/auth/users` | none | Retrieves a list of all FIO user naems |
| `/auth/webhook` | Swagger key | Retrieves the webhook for the account |
| `/building` | none | Retrieves all buildings |
| `/building/corebasebuildings` | none | Retrieves all core base buildings |
| `/building/corporationprojectbuildings` | none | Retrieves all corporation project building |
| `/building/habitationbuildings` | none | Retrieves all habitation buildings |
| `/building/planetaryprojectbuildings` | none | Retrieves all planetary project buildings |
| `/building/{BuildingTicker}` | none | Retrieves the specified building by ticker |
| `/chat/list` | none | Retries a list of channels |
| `/chat/messages` | none | Retrieves a list of messages given the queried parameters. |
| `/chat/user/{username}/{channel_id}` | none | Gets chat messages of the provided user in the provided channel_id |
| `/company` | none | Retrieves one or more company data by ONE of the following: |
| `/company/lookup` | none | Retrieves a list of companies specified via url parameters. |
| `/contracts` | Swagger key | Retrieves contracts for the given username(s) |
| `/csv/balances` | apikey (query) | Retrieves balances |
| `/csv/bids` | none | Retrieves all bids |
| `/csv/buildingcosts` | none | Retrieves building costs |
| `/csv/buildingrecipes` | none | Retrieves building recipes |
| `/csv/buildings` | none | Retrieves buildings |
| `/csv/buildingworkforces` | none | Retrieves building workforces |
| `/csv/burn` | apikey (query) | Retrieves burn |
| `/csv/contracts` | apikey (query) | Retrieves contracts |
| `/csv/cxos` | apikey (query) | Retrieves cxos |
| `/csv/cxos/historical` | apikey (query) | Retrieves historical cxos trade information |
| `/csv/inventory` | apikey (query) | Retrieves inventory |
| `/csv/localmarket` | none — needs ?planet= | Retrieves LM Ads |
| `/csv/materials` | none | Gets all materials |
| `/csv/orders` | none | Retrieves all orders |
| `/csv/planetdetail` | none | Retrieves planet detail information |
| `/csv/planetproductionfees` | none | Get all planet production fees |
| `/csv/planetreports` | none — needs ?planet= | Retrieves planet reports |
| `/csv/planetresources` | none | Retrieves all planet resources |
| `/csv/planets` | none | Retrieves all planets |
| `/csv/prices` | none | Gets all prices |
| `/csv/prices/condensed` | none | Gets all prices in a more condensed format |
| `/csv/recipeinputs` | none | Retrieves all recipe inputs |
| `/csv/recipeoutputs` | none | Retrieves all recipe outputs |
| `/csv/reclaimables` | apikey (query) | Retrieves reclaimables |
| `/csv/repairs` | apikey (query) | Retrieves repairs |
| `/csv/resources` | none | Gets all resource materials (extractable from a planet) |
| `/csv/ships` | apikey (query) | Retrieve ships |
| `/csv/sites` | apikey (query) | Retrieves sites |
| `/csv/systemlinks` | none (400 — broken?) | Retrieves system links |
| `/csv/systems` | none (400 — broken?) | Retrieves system information |
| `/csv/workforceneeds` | apikey (query) | Retrieves workforce needs |
| `/csv/workforces` | apikey (query) | Retrieves workforce data |
| `/cx/cxos` | Swagger key | Retrieves CXOS data for the provided UserName(s) |
| `/cx/cxos/historical` | Swagger key | Retrieve historical cxos data for the provided UserName(s) |
| `/cx/cxpc` | none | Retrieves CXPC data |
| `/cx/prices` | none | Retrieves all prices |
| `/cx/prices/{ExchangeTicker}` | none | Retrieves prices for a single exchange ticker |
| `/data` | Swagger key | Retrieves all data for the provided usernames(s)/group |
| `/data/burn` | Swagger key | Retrieves burn data for the provided username(s)/group |
| `/fx` | none | Retrieves FX data |
| `/gateway` | none | Retrieves gateway information |
| `/global/comexexchanges` | none | Retrieves comex exchanges |
| `/global/countries` | none | Retrieves all countries |
| `/global/extension` | none | Retrieves endpoint information for use by the extension |
| `/global/registration_url` | none | Retrieves the registration url for use by the extension |
| `/global/simulationdata` | none | Retrieves Simulation Data |
| `/global/stations` | none | Retrieves all stations |
| `/global/workforceneeds` | none | Retrieves all workforce needs |
| `/group/list` | Swagger key | Retrieves a list of all groups you are a part of |
| `/group/list/admin` | Swagger key | Retrieves a list of all groups you are an administrator of |
| `/group/list/invite` | Swagger key | Retrieves all pending invites |
| `/group/list/member` | Swagger key | Retrieves a list of all groups you are a member of |
| `/group/list/owner` | Swagger key | Retrieves a list of all groups you own |
| `/group/{GroupId}` | Swagger key | Retrives a group given a GroupId |
| `/infrastructure` | none | Retrieves infrastructure projects |
| `/localmarket` | none | Retrives all LM ads |
| `/localmarket/company/{CompanyIdentifier}` | none | Retrives ads for the provided CompanyIdentifier |
| `/localmarket/planet` | none | Retireves local market adds from the provided planet(s) |
| `/localmarket/shipping` | none | Retrieve shipping ads provided a given origin and/or destination. If neither are provided, returns all shipping ads. |
| `/localmarket/{LocalMarketIdentifier}` | none | Retrieves LM ads |
| `/localmarket/{LocalMarketIdentifier}/{LocalMarketAdId}` | none | Retrives an indvidual LM ad |
| `/map/jumpcount/{Source}/{Destination}` | none | Retrieves the number of jumps for a given source and destination |
| `/map/jumproute/{Source}/{Destination}` | none | Retrieves a jump route from a provided source and destination |
| `/map/sectors` | none | Get all sectors |
| `/map/sectors/{SearchIdentifier}` | none | Gets sectors by search |
| `/map/stars` | none | Get all stars |
| `/map/stars/{SearchIdentifier}` | none | Get all stars that match the provided SearchIdentifier |
| `/map/systems` | none | Gets all systems with a search |
| `/material` | none | Retrieves materials given the provided parameters. If no parameters given, returns all materials. |
| `/material/categories` | none | Retrieves a list of material categories |
| `/material/resources` | none | Retrieves a list of materials which are resources (extractable from a planet) |
| `/permission` | Swagger key | Retrieves grantor permissions - Permissions YOU have granted to others |
| `/permission/granted` | Swagger key | Retrieves granted permissions - Permissions granted TO you from others |
| `/permission/group/{GroupId}` | Swagger key | Retrieves the provided GroupId's permissions |
| `/permission/groupidavailable/{GroupId}` | Swagger key | Retrieves if the provided GroupId is available |
| `/planet` | none | Retrieves specified planet(s) by name, naturalid, or planet id |
| `/planet/all_planets` | none | Retrieves all planets |
| `/planet/sitecount` | none | Retrieves site count. Optional planets can be specified. |
| `/planet/sites/{PlanetIdentifier}` | none | Retrieves all sites for a provided planet identifier |
| `/planet/{PlanetIdentifier}` | none | Retrieves the specified planet by name, naturalid, or planet id |
| `/productionline` | Swagger key | Retrieves ProductionLines for the provided UserName(s) |
| `/ships` | Swagger key | Retrieves ships for the provided UserName |
| `/ships/flights` | Swagger key | GetFlights |
| `/sites` | Swagger key | Retrieves Sites for the provided UserName(s) |
| `/sites/experts` | Swagger key | Retrieves Experts for the provided UserName(s) |
| `/sites/workforces` | Swagger key | Retrieves Workforces for the provided UserName(s) |
| `/storage` | Swagger key | Retrieves Storages for the provided UserName(s) |
| `/storage/warehouseinfo` | Swagger key | Retrieves warehouse information for the provided UserName(s) / group |

## CSV endpoints — tested without a key (2026-12-17)

| Host | 200 no key | 200 no key with `?planet=` | Key via `?apikey=&username=` | 400 with no key / broken |
|---|---|---|---|---|
| rest.fnar.net | 25 | — | 5: burnrate, cxos, inventory, sites, workforce | 1: cxpc/{Ticker} (400, 0-byte body) |
| api.fnar.net | 16 | 2: localmarket, planetreports | 12: balances, burn, contracts, cxos, cxos/historical, inventory, reclaimables, repairs, ships, sites, workforceneeds, workforces | 2: systemlinks, systems |

Public CSVs on rest.fnar.net: bids, buildingcosts, buildingrecipes, buildings, buildingworkforces,
infrastructure/allinfos, infrastructure/allreports, infrastructure/infos/{Planet}, infrastructure/report/{Planet},
localmarket/buy/{Planet}, localmarket/sell/{Planet}, localmarket/ship/{Planet}, materials, orders,
planetdetail, planetproductionfees, planetresources, planets, prices, prices/condensed, recipeinputs,
recipeoutputs, systemlinks, systemplanets, systems.

Public CSVs on api.fnar.net: bids, buildingcosts, buildingrecipes, buildings, buildingworkforces,
materials, orders, planetdetail, planetproductionfees, planetresources, planets, prices, prices/condensed,
recipeinputs, recipeoutputs, resources (+ localmarket & planetreports with `?planet=`).
