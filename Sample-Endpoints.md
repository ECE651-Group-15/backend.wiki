# Create Profile
![1708995515238](https://github.com/ECE651-Group-15/backend/assets/90643292/c2000a81-abf1-4100-b761-cb1f841aa102)
# Update Profile
![1708995635746](https://github.com/ECE651-Group-15/backend/assets/90643292/0944c434-f513-4103-91d6-eb0d569f4efa)
# Get Profile
![1708995679363](https://github.com/ECE651-Group-15/backend/assets/90643292/9af987df-dd3f-4b65-bd8f-55caa9c29a46)
# Delete Profile
![1708995716619](https://github.com/ECE651-Group-15/backend/assets/90643292/f94e01da-fb61-4e6a-b018-6fc776743090)
# Login
![1708995923973](https://github.com/ECE651-Group-15/backend/assets/90643292/73098cc9-d94f-4e0f-954a-647382889897)
# Get Profile By Page
![1708995964346](https://github.com/ECE651-Group-15/backend/assets/90643292/44411574-5611-4c8e-8b26-8d809ae42096)
# Create Listing
![1708996179853](https://github.com/ECE651-Group-15/backend/assets/90643292/80ba08a5-2097-4430-b618-df002832980e)
# Get Listing
![1708996231562](https://github.com/ECE651-Group-15/backend/assets/90643292/c22648e5-4b98-4465-9833-2e3bbe0e971b)
# Update Listing
![1708996282862](https://github.com/ECE651-Group-15/backend/assets/90643292/12c249bb-5fb0-4240-bf52-09774e4700be)
# Delete Listing
![1708996328998](https://github.com/ECE651-Group-15/backend/assets/90643292/77712b53-061d-4af3-aeb2-6ff39483fdce)
# Get Listing By Page
![1708996368846](https://github.com/ECE651-Group-15/backend/assets/90643292/27c050e3-544d-4bd2-84fd-b13100e4532b)
# Get Listing And Customer Information
![1708996465446](https://github.com/ECE651-Group-15/backend/assets/90643292/eea4567d-bbd1-41ba-a634-37e93330541e)
# Star Listing
![1708996518469](https://github.com/ECE651-Group-15/backend/assets/90643292/b2a5ef50-903c-4340-a8a4-2e9ece03f118)
# Get A Customer's Starred Listings
![1708996654925](https://github.com/ECE651-Group-15/backend/assets/90643292/73fd6e12-a9d5-4125-8e2a-5ca70ba34855)
# Get A Customer's Posted Listings
![1708996740795](https://github.com/ECE651-Group-15/backend/assets/90643292/7ba722f0-4d7a-46ec-9b4c-b368aadd8585)
# Unstar A Listing
![1708996804351](https://github.com/ECE651-Group-15/backend/assets/90643292/5c56cb24-512e-4d9f-a8dc-054316d529ee)


| Method | Path                                                 | Path Parameters     | Body                  | Successful Response     |
|--------|------------------------------------------------------|---------------------|-----------------------|-------------------------|
| POST   | `{{baseUrl}}/v1/api/listings/create-listing`         | -                   | `CreateListingObject` | `ListingDetails Object` |
| POST   | `{{baseUrl}}/v1/api/listings/get-listing/:listingId` | `listingId: String` | -                     | `ListingDetails Object` |
