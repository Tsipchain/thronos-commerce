# Aisthetic Stores — business profile and physical editions

## Profile
The existing `aisthetic` tenant owns the storefront, catalog and orders. Its
categories cover decorative fountains, artificial flowers, cherry blossom decor,
home decoration and seasonal gifts. The profile copy describes these categories;
it does not assert stock, prices, delivery times or product availability.

Before publishing, review the tenant's deployed data volume and update the
profile through the existing authenticated Commerce admin workflow. Repository
seed data does not automatically replace a persistent tenant volume. Confirm
branding, contact details, shipping, returns and payment settings with the owner.

## Physical editions
The Thronos core physical-assets registry owns asset registration, design hashes,
edition numbers, production jobs and NFT association. Commerce owns product
listing and shipping. Use the existing authenticated signed-intent interfaces;
never put a claim secret, wallet key or address in public product metadata.

For each approved design, record its design hash, edition size, creator approval,
print material, dimensions, cost and fulfillment contact. Register each serial
and verify the NFT association and ownership before accepting a claim. Use a
single-use claim and keep delivery details private. Reconcile physical handoff
with the registry and order status. Do not promise delivery until the printer
and shipping process are confirmed.

## Giveaway boundary
The Earn campaign and its eligibility rules are managed by Earn. A giveaway
must have separately approved rules, a funded physical inventory, a fixed
claim deadline, and a documented winner verification and replacement process.
Do not enable a prize or issue an NFT from this profile change. Obtain explicit
approval for any production listing or campaign activation.
