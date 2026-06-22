# ---- Build stage ----
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src

# Restore first (cached unless the .csproj changes)
COPY app2.csproj .
RUN dotnet restore app2.csproj

# Copy the rest and publish a Release build
COPY . .
RUN dotnet publish app2.csproj -c Release -o /app

# ---- Runtime stage ----
FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS runtime
WORKDIR /app
COPY --from=build /app .

# Listen on plain HTTP 8080 inside the container (no dev cert needed)
ENV ASPNETCORE_HTTP_PORTS=8080
EXPOSE 8080

ENTRYPOINT ["dotnet", "app2.dll"]
