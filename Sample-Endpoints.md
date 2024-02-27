# Profile Operation
| Method | Path                                                 | Path Parameters     | Body                  | Successful Response     |
|--------|------------------------------------------------------|---------------------|-----------------------|-------------------------|
| POST   | `{{baseUrl}}/v1/api/profile/create-profile`         | -        | `CreateCustomerProfile Object` | `CustomerProfile Object` |
| POST   | `{{baseUrl}}/v1/api/profile/update-profile`         | -         | `UpdateCustomerProfile Object` | `UpdateCustomerProfileResult Object` |
| POST   | `{{baseUrl}}/v1/api/profile/get-profile/{profile-id}`      |   `profileId:String`    | - | `CustomerProfile Object` |
| POST   | `{{baseUrl}}/v1/api/profile/delete-profile/{profile-id}`   |   `profileId:String`    | - | `CustomerProfile Object` |
| POST   | `{{baseUrl}}/v1/api/profile/login`         |  -   | `Login Object` | `CustomerProfile Object` |
| POST   | `{{baseUrl}}/v1/api/profile/get-profile/page`   |   -    | `page:int,pagesize:int` | `CustomerProfile Object` |

# Listing Operation
| Method | Path                                                 | Path Parameters     | Body                  | Successful Response     |
|--------|------------------------------------------------------|---------------------|-----------------------|-------------------------|
| POST   | `{{baseUrl}}/v1/api/listing/create-listing`         | -        | `Createlisting Object` | `ListingDetails Object` |
| POST   | `{{baseUrl}}/v1/api/listing/get-listing`  | `listingId:String`   | - | `ListingDetails Object` |
| POST   | `{{baseUrl}}/v1/api/listing/update-listing` | -  | `updatelisting Object` | `UpdateListingResult Object` |
| POST   | `{{baseUrl}}/v1/api/listing/delete-listing/{listingId}`   |   `listingId:String`    | - | `ListingDetails Object` |
| POST   | `{{baseUrl}}/v1/api/listing-profile/get-listing-page`         |  -   | `page:int,pagesize:int` | `ListingDetails Object` |
| POST   | `{{baseUrl}}/v1/api/listing-profile/listing/{listingId}/customer/`   |   `listingId:String`    | - | `ListingWithCustomerInfo Object` |
| POST   | `{{baseUrl}}/v1/api/listing-profile/star-listing`         |  -   | `StarListing Object` | `ListingStarResult Object` |
| POST   | `{{baseUrl}}/v1/api/listing-profile/unstar-listing`         |  -   | `StarListing Object` | `ListingUnStarResult Object` |
| POST   | `{{baseUrl}}/v1/api/listing-profile/starred-listings`         |  -   | `GetCustoemrListingDto Object` | `StarredListingPageDto Object` |
| POST   | `{{baseUrl}}/v1/api/listing-profile/get-customer-posted-listings`         |  -   | `GetCustomerListingsDto Object` | `PostedListingPageDto Object` |
