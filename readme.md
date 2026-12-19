## AHPULL - Pull all auctions from all Classic WoW Auction Houses (Era, Progression, and Forever)

### Runs automatically, given client_id and client_secret as env variables, and a path mapped to /data

Forever has no realms — auction houses hang off rulesets instead, and each
house is pulled twice: once for single-item auctions (bid/buyout) and once
for stackable commodities (unit_price). Both write to the same CSV format;
whichever price field doesn't apply to a row is left blank.

CSV columns: `region;connectedRealmOrRulesetId;auctionHouseId;auctionId;fetchedAtMs;itemId;itemRand;itemSeed;timeLeft;bid;buyout;quantity;unitPrice`

Ex.
docker run -dt --name=ahpull \
-v /your/local/data/dir:/data \
-e client_id='foo' \
-e client_secret='bar' \
--name ahpull ahpull
