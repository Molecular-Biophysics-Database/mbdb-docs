# App Issues
(list updates daily)

### ITC Detailed record view shows the cell sample under “Sample in syringe”

## Summary

On the public MBDB 1.5.5 deployment, the ITC Detailed record view repeats the cell sample under **Sample in syringe**.

## Steps to reproduce

1. Open either published ITC record below.
2. In **Record view**, go to **Measurements → Measurement 1** and check **Sample in cell** and **Sample in syringe**.
3. Switch to **Detailed record view** and compare the same two sections.

| Record | Sample in cell in both views | Sample in syringe in Record view (expected) | Sample in syringe in Detailed record view (actual) |
| --- | --- | --- | --- |
| [cfdqd-hmw49](https://mbdb-data.org/itc/cfdqd-hmw49) | Anti-thrombin, 0.011 mM | High-affinity heparin, 0.5 mM, and low-affinity heparin, 0.5 mM | Anti-thrombin, 0.011 mM |
| [1k2e7-74459](https://mbdb-data.org/itc/1k2e7-74459) | EDTA, 0.2 mM | Calcium, 2.2 mM | EDTA, 0.2 mM |

## Expected behaviour

Both views should display the cell and syringe samples from their respective metadata fields. Export form each record contains distinct `sample_in_cell` and `sample_in_syringe` entries.

## Cause and suggested fix

Both `ITCSampleDetailedView` components receive `measurement.sample_in_cell`. Pass `measurement.sample_in_syringe` to the component labelled **Sample in syringe**.

### rdm-14: communities

Part of the rdm-14 (InvenioRDM 14 / OARepo 14) roadmap.

Big task: use communities in MBDB. Decide what a community is for MBDB, its roles (owner, curator, submitter, member are configured in `invenio.cfg`), the community workflow (`common/workflows/default.py`, review before publishing as in the individual workflow), community pages and DOI prefixes. Break it into smaller issues once specified.

### rdm-14: ORCID login in local development

Part of the rdm-14 (InvenioRDM 14 / OARepo 14) roadmap.

Set up and test ORCID login locally (ORCID public API client, redirect URI `https://127.0.0.1:5000/oauth/authorized/orcid/`, credentials in `~/.envrc.local`), then document it in README.md.

### rdm-14: decide how extensive the tests should be

Part of the rdm-14 (InvenioRDM 14 / OARepo 14) roadmap.

To be specified: which levels of tests we want (unit tests without services as now in CI, integration tests with database/search, JS tests of the forms, UI/end-to-end) and how much coverage.

Pull requests:
- #650

### Measurements are tedious to input 

 It is annoying to always repeat the same values in the case of the measurements. For example, the name is the same, the concentration of the target, the chemical environment and the ‘container’ ...

### Include option reuse person information in more sections 

It could be great to include an option to indicate that the ‘principal contact’ is the same as the ‘depositor’ in order to not repeat information and reduce the number of fields the user has to complete manually.

### Vocabulary API performance

Performance of the vocabulary API appears to be slow, particularly when a larger number of items is requested.

On the testing setup that I have available there are 1003 items present in the "organisms" vocabulary. mbdb-app is running in development mode in a VM form a mechanical disk. The VM is accessed via a guest-host network bridge. A request to fetch all 1003 items from the vocabulary often fails with a timeout error. The timeout is set 15 (fifteen) seconds, which should be more than enough to retrieve around ~1000 entries. If the timeout is reduced even further, (say to 1500 ms) even queries with the `?suggest` parameter begin to time out.
The "affiliations" vocabulary (with 1000 entries) fares a little better but a fetch of the entire vocabulary still takes over 5 secs. 

These results are very well reproducible.

The questions that should probably be asked:
- Why is there such a performance disparity between two vocabularies that have the same number of entries?
- Is this performance expected or is this some defect of the development setup?

### Deposition form - autofilling owner infomation and usage information

Tester notes that:

Depositor and Principal Contact

Is it possible to have a button to autofill the information from the owner information? It would save time!

I wonder if people will really fill out all of these (owner, depositor, principal contact) with different information… how do you see this information being used?

Once someone is registered in the database, will they be searchable to include automatically, or are you relying on them entering orcid to be able to link all of the records associated with that person?


