# Deposition

## Metadata

The endpoint is:

`https://mbdb-data.org/api/records/<model>/`

Where:
  * `<model>` is one of `bli, itc, mst, spr, mp`

Example using curl:

```bash
curl -XPOST \
  -H "Authorization: Bearer BtMgKKIxJl838fN25PHRQtacuTJwTan0GYvDbXDB7PXoPYSHcugjZSrXQu6Y" \
  -H "Content-Type: application/json" \
  -d "@test_mst.json" \
  https://mbdb-data.org/api/records/mst/
```

## Associated files

In order to upload a file, a (minimal) metadata record already needs to exist.
Unlike with the metadata record, it takes multiple steps to upload each file:

 1. Create file entry with file metadata
 2. Upload the file
 3. Commit the changes

### Create file entry with file metadata

The endpoint is:

`https://mbdb-data.org/api/records/<model>/<record-id>/draft/files`

Where:
  * `<model>` is one of `bli, itc, mst, spr, mp`
  * `<record-id>` is the record id

The filename(s) should be supplied in the body of the request as
the following JSON array:
```json
[{"key": "<file-name>"}]
```
Where:
  * `<file-name>` is the filename (including extension)

The file metadata should be uploaded as a JSON and included
in the body of the request (see [Files](../../datamodel/files.md#fields-available-in-files-metadata)
for available metadata fields).

Example using curl:

```bash
curl -XPOST \
  -H "Authorization: Bearer BtMgKKIxJl838fN25PHRQtacuTJwTan0GYvDbXDB7PXoPYSHcugjZSrXQu6Y" \
  -H "Content-Type: application/json" \
  -d '[{"key": "example-file.txt",
        "metadata": {
				              "content_type": "Text",
				              "context": "Raw measurement data",
				              "creation_date": "2026-11-30",
				              "originates_from": "Instrument software",
                      "description": "Example description"
			              }
        }]' \
  "https://mbdb-data.org/api/records/mst/x8wnj-bbe85/draft/files"

```

### Upload file content

The endpoint is:

`https://mbdb-data.org/api/records/<model>/<record-id>/draft/files/<file-name>/content`

Where:
  * `<model>` is one of `bli, itc, mst, spr, mp`
  * `<record-id>` is the record id
  * `<file-name>` is the filename (including extension)

The file content should be uploaded as an octet-stream and include the content
of the file in the request of the body

Example using curl:

```bash
curl -XPUT \
  -H "Authorization: Bearer BtMgKKIxJl838fN25PHRQtacuTJwTan0GYvDbXDB7PXoPYSHcugjZSrXQu6Y" \
  -H "Content-Type: application/octet-stream" \
  -d '@example-file.txt' \
  "https://mbdb-data.org/api/records/mst/x8wnj-bbe85/draft/files/example-file.txt/content"
```

### Commit changes to file

The endpoint is:
`https://mbdb-data.org/api/records/<model>/<record-id>/draft/files/<file-name>/commit`

Where:
  * `<model>` is one of `bli, itc, mst, spr, mp`
  * `<record-id>` is the record id
  * `<file-name>` is the filename (including extension)

Example using curl:

```bash
curl -XPOST \
  -H "Authorization: Bearer BtMgKKIxJl838fN25PHRQtacuTJwTan0GYvDbXDB7PXoPYSHcugjZSrXQu6Y" \
  "https://mbdb-data.org/api/records/mst/x8wnj-bbe85/draft/files/example-file.txt/commit"
```