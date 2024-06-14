#### Introduction

In our project, we are utilizing **AutoMapper** to simplify the conversion of objects between our different layers. Additionally, we are using the primary and secondary adapter pattern to structure our architecture more efficiently, which is a key feature of hexagonal architecture.

#### Setting Up AutoMapper

**AutoMapper** is a library that helps map properties from one object to another. This is especially useful when we need to transfer data between objects from different layers, such as DTOs (Data Transfer Objects) and domain entities.

##### Steps to Configure AutoMapper

1. **Installation**: Ensure that the `AutoMapper` package is installed in the project. (Packages are already installed in the projects)
   ```shell
   dotnet add package AutoMapper
   dotnet add package AutoMapper.Extensions.Microsoft.DependencyInjection
   ```

2. **Create Mapping Profiles**: AutoMapper profiles are defined by creating a class that inherits from `Profile`. In this class, we configure the mappings between our DTOs and entities. (New profiles should be added if new DTOs are created)

   ```csharp
   using AutoMapper;
   using EventMS.Application.DTOs;
   using EventMS.Domain.Entities;

   namespace EventManagementSystemAPI.MappingProfile
   {
       public class MappingProfile : Profile
       {
           public MappingProfile()
           {
               // create the profiles
               CreateMap<EventDto, Event>();
               CreateMap<UpdateEventDto, Event>();
           }
       }
   }
   ```

3. **Register AutoMapper in the Dependency Container**: In `Program.cs`, we register AutoMapper in the application's dependency container.

   ```csharp
   using AutoMapper;
   using EventManagementSystemAPI.MappingProfile;

   var builder = WebApplication.CreateBuilder(args);

   // Register AutoMapper
   var mapperConfig = new MapperConfiguration(mc =>
   {
       mc.AddProfile(new MappingProfile());
   });

   IMapper mapper = mapperConfig.CreateMapper();
   builder.Services.AddSingleton(mapper);
   builder.Services.AddAutoMapper(AppDomain.CurrentDomain.GetAssemblies());

   // Other service registrations
   ```

#### Using Ports in Primary Adapters

In our architecture, we use the port and adapter pattern to ensure the separation of concerns and improve code maintainability.

- **Primary Adapters**: These are the entry points to the application, such as controllers. They handle receiving requests and delegate logic to the appropriate use cases.
- **Ports**: These are interfaces that define the operations that must be implemented by secondary adapters or services.

##### Example of a Primary Adapter and Port

1. **Port (Interface)**: We define a port in the application layer.

   ```csharp
   using EventMS.Application.DTOs;
   using EventMS.Domain.Entities;

   namespace EventMS.Application.Port
   {
       public interface ICreateEventUseCase
       {
           Event Execute(EventDto eventDto);
       }
   }
   ```

2. **Primary Adapter (Use Case)**: We implement the port in a use case class in the application layer.

   ```csharp
   using AutoMapper;
   using EventMS.Application.DTOs;
   using EventMS.Application.Port;
   using EventMS.Domain.Entities;
   using EventMS.Domain.Interfaces;

   namespace EventMS.Application.UseCases
   {
       public class CreateEventUseCase : ICreateEventUseCase
       {
           private readonly IEventRepository _eventRepository;
           private readonly IMapper _mapper;

           public CreateEventUseCase(IEventRepository eventRepository, IMapper mapper)
           {
               _eventRepository = eventRepository;
               _mapper = mapper;
           }

           public Event Execute(EventDto newEventDto)
           {
               var newEvent = _mapper.Map<Event>(newEventDto);

               if (string.IsNullOrWhiteSpace(newEvent.Title) || newEvent.Date == default || newEvent.Time == default || string.IsNullOrWhiteSpace(newEvent.Location))
               {
                   throw new ArgumentException("Missing mandatory fields: title, date, time, location.");
               }

               if (_eventRepository.EventExists(newEvent.Title, newEvent.Date, newEvent.Location))
               {
                   throw new InvalidOperationException("An event with the same title, date, and location already exists.");
               }

               _eventRepository.AddEvent(newEvent);
               return newEvent;
           }
       }
   }
   ```

#### Singleton Pattern

In our dependency injection setup, we use the **Singleton pattern** for the `IMapper` instance. This ensures that there is only one instance of `IMapper` throughout the application, which is shared across all components that require it. 

```csharp
builder.Services.AddSingleton(mapper);
```

The Singleton pattern restricts the instantiation of a class to a single instance, providing a global point of access to that instance.
