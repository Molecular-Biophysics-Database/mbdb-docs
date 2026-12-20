# App Issues
(list updates daily)

### rdm-14: communities

Part of the rdm-14 (InvenioRDM 14 / OARepo 14) roadmap.

Big task: use communities in MBDB. Decide what a community is for MBDB, its roles (owner, curator, submitter, member are configured in `invenio.cfg`), the community workflow (`common/workflows/default.py`, review before publishing as in the individual workflow), community pages and DOI prefixes. Break it into smaller issues once specified.

### rdm-14: decide how extensive the tests should be

Part of the rdm-14 (InvenioRDM 14 / OARepo 14) roadmap.

To be specified: which levels of tests we want (unit tests without services as now in CI, integration tests with database/search, JS tests of the forms, UI/end-to-end) and how much coverage.

Pull requests:
- #650

### Vocabulary API performance

Performance of the vocabulary API appears to be slow, particularly when a larger number of items is requested.

On the testing setup that I have available there are 1003 items present in the "organisms" vocabulary. mbdb-app is running in development mode in a VM form a mechanical disk. The VM is accessed via a guest-host network bridge. A request to fetch all 1003 items from the vocabulary often fails with a timeout error. The timeout is set 15 (fifteen) seconds, which should be more than enough to retrieve around ~1000 entries. If the timeout is reduced even further, (say to 1500 ms) even queries with the `?suggest` parameter begin to time out.
The "affiliations" vocabulary (with 1000 entries) fares a little better but a fetch of the entire vocabulary still takes over 5 secs. 

These results are very well reproducible.

The questions that should probably be asked:
- Why is there such a performance disparity between two vocabularies that have the same number of entries?
- Is this performance expected or is this some defect of the development setup?


