FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
WORKDIR /src
COPY . .
RUN dotnet restore esham.PL/esham.PL.csproj
RUN dotnet publish esham.PL/esham.PL.csproj -c Release -o /app

FROM mcr.microsoft.com/dotnet/aspnet:9.0
WORKDIR /app
COPY --from=build /app .
ENV ASPNETCORE_URLS=http://0.0.0.0:${PORT:-10000}
CMD ["dotnet", "esham.PL.dll"]