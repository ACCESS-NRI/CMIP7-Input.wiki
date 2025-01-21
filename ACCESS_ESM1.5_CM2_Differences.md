# ACCESS-ESM1.5-CM2 differences affecting input

ACCESS-ESM1.5 and ACCESS-CM2 differ in many ways that are relevant to input file formats, contents and processing.

## UM differences

### Differences in aerosol scheme

See [MOSRS GA ticket #60](https://code.metoffice.gov.uk/trac/GA/ticket/60) and especially [the ticket details](https://code.metoffice.gov.uk/trac/GA/wiki/ticket/60/TicketDetails) and [full ticket details](https://code.metoffice.gov.uk/trac/GA/wiki/ticket/60/TicketDetails60). To allow for the [development of the UKESM model](https://code.metoffice.gov.uk/trac/UKESM/attachment/wiki/Timeline/UKCA_GLOMAP_MODE_development_plan13-14.pdf), between UM vn8.6 and UM vn10.2 the UM aerosol scheme was changed from the [CLASSIC aerosol scheme](https://code.metoffice.gov.uk/doc/um/vn13.7/papers/umdp_020.pdf) to the [GLOMAP-mode UKCA aerosol scheme](https://code.metoffice.gov.uk/doc/um/vn13.7/papers/umdp_084.pdf). This affected many stash codes and ancillary files. Consequently, the aerosol-related ancillary files for ACCESS-ESM1.5 (UM vn7.3) and [ACCESS-CM2 (UM vn10.6, GA7.1)](https://www.publish.csiro.au/ES/pdf/ES19040) for each of the same CMIP6 forcings are completely different.



