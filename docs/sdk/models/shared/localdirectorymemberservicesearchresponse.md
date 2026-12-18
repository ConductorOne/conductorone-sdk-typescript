# LocalDirectoryMemberServiceSearchResponse

LocalDirectoryMemberServiceSearchResponse returns a page of local directory members.

## Example Usage

```typescript
import { LocalDirectoryMemberServiceSearchResponse } from "conductorone-sdk-typescript/sdk/models/shared";

let value: LocalDirectoryMemberServiceSearchResponse = {};
```

## Fields

| Field                                                                                       | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `list`                                                                                      | [shared.LocalDirectoryMember](../../../sdk/models/shared/localdirectorymember.md)[]         | :heavy_minus_sign:                                                                          | Members matching the search request.                                                        |
| `nextPageToken`                                                                             | *string*                                                                                    | :heavy_minus_sign:                                                                          | Pagination token to retrieve the next page of results, or empty when no more results exist. |