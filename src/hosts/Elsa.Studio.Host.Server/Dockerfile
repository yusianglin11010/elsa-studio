FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
WORKDIR /app
EXPOSE 80
EXPOSE 443

FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
WORKDIR /src
COPY . .
WORKDIR "/src/src/hosts/Elsa.Studio.Host.Server"
RUN dotnet restore "Elsa.Studio.Host.Server.csproj"
RUN dotnet build "Elsa.Studio.Host.Server.csproj" -c Release -o /app/build

FROM build AS publish
RUN dotnet publish "Elsa.Studio.Host.Server.csproj" -c Release -o /app/publish

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "Elsa.Studio.Host.Server.dll"]
