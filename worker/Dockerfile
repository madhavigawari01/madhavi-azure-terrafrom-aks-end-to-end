# Build stage: compiles the program for amd64
FROM mcr.microsoft.com/dotnet/sdk:7.0 AS build

# Accept target architecture as a build argument
ARG TARGETARCH
WORKDIR /source

# Copy project file and restore dependencies
COPY *.csproj .
RUN dotnet restore -a $TARGETARCH

# Copy source and publish
COPY . .
RUN dotnet publish -c Release -o /app -a $TARGETARCH --self-contained false --no-restore

# Runtime stage
FROM mcr.microsoft.com/dotnet/runtime:7.0
WORKDIR /app
COPY --from=build /app .
ENTRYPOINT ["dotnet", "Worker.dll"]
