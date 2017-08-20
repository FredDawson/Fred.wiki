yeah so we get the measurement from variant grams, but at one point we were going to move grams to a measurement table that hands off variant, and then measurement on checkout line item wouldve been created from the product variant measurements

we realized that wasnt great architecture and doesnt represent the real world, measurements should hang off inventory

so we ditched that table but theres legacy code in there that we were gonna switch with inventory code - we just didnt get there yet
 
there was a leak where the product variant measurements were exposed and some shops ended up creating those records
 
so the problem was that the pristine checkout line item measurements were being created from those now instead of grams

cause of the nature of the rewind

this was all related to [ticket](https://shopify.zendesk.com/agent/tickets/6636667)