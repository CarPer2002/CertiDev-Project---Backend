# Build stage
FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
WORKDIR /src

# Copiar csproj y restaurar
COPY CertiDevService/CertiDevService.csproj CertiDevService/
RUN dotnet restore CertiDevService/CertiDevService.csproj

# Copiar todo el proyecto y compilar
COPY CertiDevService/ CertiDevService/
WORKDIR /src/CertiDevService
RUN dotnet publish -c Release -o /app

# Runtime stage
FROM mcr.microsoft.com/dotnet/aspnet:9.0 AS final
WORKDIR /app
COPY --from=build /app .

EXPOSE 8080

ENV ASPNETCORE_URLS=http://0.0.0.0:8080

ENTRYPOINT ["dotnet", "CertiDevService.dll"]
