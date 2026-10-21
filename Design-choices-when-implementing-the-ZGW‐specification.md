# > 1.0.0
## Bugs in VNG spec
Issue: [2479](https://github.com/open-zaak/open-zaak/issues/2479)

Catalogi 1.3.3 wrongly added `zaaktypeIdentificaties` to the request body Informatieobjecttype and added field names that should have been plural. These fields will be deprecated and removed in the next major release. 

Open Zaak cannot implement `zaaktypeIdentificaties` on the Informatieobjecttype request body because this is done through `zaaktype-informatieobjecttypen`. And to not have to keep changing the Open Zaak specification we have opted to also implement `besluittypeOmschrijvingen` & `informatieobjecttypeOmschijvingen` already (instead of `besluittypeOmschrijving` & `informatieobjecttypeOmschijving`).

## Expand

### Arbitrary depth
Open Zaak will not allow expanding to arbitrary depth and will instead keep the hardcoded expand options (listed in the api spec) for peformance reasons.

### Expand on URL fields
Open Zaak will not add expand on url fields because Open Zaak should not call external APIs. The fields in question are
- Zaken API
  - zaak.communicatiekanaal
  - zaak.productenOfDiensten
  - zaak.selectielijstklasse
  - rol.betrokkene
  - status.gezetdoor.betrokkene
  - zaakobject.object
- TODO check other APIs

# > 2.0.0
## Types in different applications
In < 2.0.0 all types were in the same catalogi API/app but in 2.0.0 types will live in the same API as their instances (zaak together with zaaktype & informatieobject with informatieobjecttype).

### Validation
Zaaktypen (& besluittypen) define a list of allowed informatieobjecttypen (IOTs) for their instances. in < 2.0.0 these iots were only "internal" ones. but in 2.0.0 ZTs (& BTs) also have to allow "external" IOTs because the IO and IOT are now always in the same app.

Because Open Zaak should not call external APIs some validation now only works for internal relations. The client talking to Open Zaak should validate the external objects.

- Publishing a zaaktype only checks internal IOTs if they are published
- TODO list other validation not done for external relations

### omschrijving fields
- fields like `besluittype.vastgelegd_in`, `resultaattype.informatieobjectype_omschrijving` & informatieobjecttypeOmschrijvingen (Catalogi API 1.3.3) add the IOT omschrijving directly to the response of a related object. Because Open Zaak should not call external APIs these fields will only list the omschrijvingen of internal IOTs.
