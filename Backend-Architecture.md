## Project architecture
Our project uses onion architecture, instead of using api, we have resources class which is under infrastructure layer.
We have three layers but we decided to organize them into two packages: 
- domain (has `service` class and `domain` objects)
- infrastructure (which has the resources / api layer, and the persistence layer which utilized panache within `sql` under `infrastructure`)

### What's a dto?
- A dto is a data transfer object, it's used to transfer data between layers, for example, from the resource layer to the service layer.
- It's a good practice to use dto's to avoid exposing the domain objects to the outside world.
- `dto.in` is the data FE (front-end) send to us, and `dto.out` is the data we send to the FE.
  - For example: when we create a listing, we receive `createListingDto` which is in `dto.in`, this is what FE send us.
  - And we receive the data, do some validation, save it in the db, and then send it back to FE, what we send is `listingDetailsDto` which is in `dto.out`. This is what we send to FE.

- We have a `mapper` class in the infrastructure layer, which is used to map the domain objects to dto's and vice versa, in this case, the mapper is called `toDomain` and `fromDomain` 

### What's a resource?
- A resource is a class that handles the incoming requests, it's the entry point of the application.
- It's a good practice to use resources to handle the incoming requests, and then delegate the work to the service layer.
- We have a `service` class in the domain layer, which is used to handle the business logic, in this case, the service is called `listingService`

### What's Entity?
- An entity is a class that represents a table in the db, in this case, we have a `Listing` class which represents the `listing` table in the db.
- We have a `repository` class in the infrastructure layer, which is used to handle the db operations, in this case, the repository is called `ListingRepository`
- We have a `mapper` class in the infrastructure layer, which is used to map the entity to domain objects and vice versa, in this case, the mapper is called `toEntity` and `fromEntity`
- For example: We have a `ListingRepository` class in the infrastructure layer, which is used to handle the db operations.
- For example: We have a `ListingService` class in the domain layer, which is used to handle the business logic.
- For example: We have a `ListingResource` class in the infrastructure layer, which is used to handle the incoming requests.