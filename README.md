# Outlaw's Inventory Device Profiles — catalog v29

191 external profiles: 106 DJI consumer/hobbyist devices, 78 Fujifilm X-system products, Sennheiser MOMENTUM 4 Wireless, APsystems ECU-R, myenergi zappi V2.1, HiBy R1, M-VAVE FM-1 and two Behringer X-TOUCH controllers. See [coverage and exceptions](COVERAGE.md).

Kobo Clara BW and Glo HD profiles require Outlaw's Inventory v0.18.68 or newer; other profiles retain their existing minimum versions. Publish/synchronize this catalog after upgrading the app. Profiles download on demand only for matched devices.

Build and validate with `python scripts/build_catalog.py --catalog-version 29` (PyYAML and jsonschema required). Runtime JSON and index are generated from YAML; do not edit generated profiles directly.

Catalog v29 applies DJI four-component version normalization to all DJI device profiles and repairs DJI Osmo Action 4 release-note discovery. Normalization requires OI v0.18.30 or newer; other version formats retain their existing comparison.

Catalog v28 corrects the DJI Neo 2 firmware comparison for both condensed and four-component DJI versions.

Catalog v27 adds the FNIRSI DSO-510 profile, requiring OI v0.18.70 or newer.

Catalog v26 adds FNIRSI HS-02B, LCR-P1 and 2C53T profiles. These require OI v0.18.70 or newer; upgrade the application before synchronizing the catalog. Additional FNIRSI profiles must explicitly identify both the catalog product and the exact firmware model.

Catalog v25 adds the Kobo Glo HD N437, checking the Kobo API for its kobo6 firmware family.

Catalog v24 corrects DJI version comparisons for Air 3, Flip, Mavic 2 Pro/Zoom and Phantom 4 Pro/Pro+ V2.0, and repairs release-note discovery for Goggles 2, Goggles Integra and Mic Mini 2S.

Catalog v23 updates the DJI O4 Air Unit profile to compare the condensed and four-component firmware version formats published by DJI.

Catalog v22 adds a Kobo Clara BW N365 profile using the community Kobo API proxy and a strictly validated Kobo download URL. An unspecified Clara BW, P365 or N365B does not match this profile.

The catalog is published at the existing repository root. Preserve `catalog/index.json`, `catalog/profiles/`, profiles, schemas and manifest. Firmware versions are fetched from the declared official source at check time.

Catalog v19 repairs the verified myenergi zappi V2.1 / multiphase profile for Myenergi's new Help Centre card layout. It reads the one exact `zappi-v21` row in the existing official JSON API and currently detects firmware 5.794, released 9 June 2026.

Catalog v18 adds verified Behringer X-TOUCH ONE and X-TOUCH profiles. They read only the official product page's JSON-LD Firmware metadata for the exact product name and SKU. The pages currently declare firmware 1.11.0 and 1.25.0 respectively; Behringer does not publish release dates or release notes there.

Catalog v16 adds a verified M-VAVE FM-1 profile. It reads the exact PC Firmware item and currently detects V16, dated 21 October 2026.

Catalog v17 updates the DJI RC Motion 3 profile. DJI alternates between the condensed `01.00.0200` and four-component `01.00.02.00` notation; the profile declares those spellings equivalent.

Catalog v15 adds a verified HiBy R1 profile, which reads the exact official R1 firmware entry from the HiBy Help Center and currently detects v2.0.

Catalog v14 adds a verified myenergi zappi V2.1 / multiphase profile. It reads Myenergi's public Help Centre API rather than the Cloudflare-protected release-notes listing. The generic `json_html_release_table` capability requires Outlaw's Inventory v0.18.27 or newer.

Catalog v9 adds 75 verified Fujifilm profiles: 50 X-series cameras and 25 XF/XC X-mount lenses. Together with the three existing Fujifilm profiles, it covers 51 cameras and 27 lenses. Each profile reads its own official Fujifilm firmware page; the overview pages are used for discovery only. GFX, GF and ETERNA remain outside this consumer/hobbyist release.

The builder validates all inputs and duplicate identities before publishing, stages complete output, and recovers prior artifacts on publication failure.
