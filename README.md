# CZĘŚĆ OBOWIĄZKOWA  

# 1. Opis Aplikacji 
## Zaimplementowana aplikacja umożliwia:
- rejestrację i logowanie użytkowników (JWT)
- dodawanie postów
- przeglądanie postów innych użytkowników
## Istotne cechy implementacyjne:
- backend udostępnia REST API napisane w Node.js + Express
- frontend w React komunikuje się z backendem przez `/api` 
- dane użytkowników i postów przechowywane są w MongoDB
- aplikacja została skonteneryzowana przy użyciu Docker
- obrazy Docker zostały zbudowane lokalnie i użyte bez DockerHub (`imagePullPolicy: IfNotPresent`)  

# 2. Architektura wdrożenia w Minikube

## Aplikacja została wdrożona w klastrze Minikube z wykorzystaniem następujących zasobów Kubernetes:

## Backend
- Deployment (2 repliki – zapewnienie dostępności),
- Service (ClusterIP) – komunikacja wewnątrz klastra,
- Secret – dane wrażliwe (JWT, dane do bazy).
## Baza danych
- StatefulSet – MongoDB jako komponent stanowy,
- Headless Service – stabilna nazwa DNS,
- Secret – dane logowania do bazy.
## Frontend
- Deployment (2 repliki),
- Service (ClusterIP) – wystawienie aplikacji frontendowej.
## Dostęp zewnętrzny
- Ingress – routing ruchu HTTP  

# Niezbędne polecenia
## Konfiguracja środowiska Docker dla Minikube
```bash
eval $(minikube docker-env)
```
## Budowanie obrazów Docker
```bash
docker build -t brilliant-backend ./server
docker build -t brilliant-frontend ./client
```
## Wdrożenie zasobów Kubernetes
```bash
kubectl apply -f k8s/
```
## Uruchomienie tunelu sieciowego Minikube
```bash
minikube tunnel
```
## Konfiguracja nazwy domenowej
W celu umożliwienia dostępu do aplikacji pod adresem: http://brilliantapp.zad  
dodano następujący wpis do pliku `/etc/hosts`:
```
127.0.0.1 brilliantapp.zad
```

# 3. Ilustracji


---

# CZĘŚĆ NIEOBOWIĄZKOWA  

# 1. Opis zmian w aplikacji

W ramach aktualizacji zmodyfikowano endpoint `/api/posts/health`, zmieniono odpowiedź z `OK` na `Api v.2`.  
Zbudowano nową wersję obrazu backendu: `brilliant-backend:v2`
```bash
docker build -t brilliant-backend:v2 ./server
```
Aktualizacja została przeprowadzona poleceniem
```bash
kubectl set image deployment/backend backend=brilliant-backend:v2
```
Kubernetes wykonał rolling update, stopniowo zastępując stare pody nowymi bez przerywania dostępności usługi.
Podczas wprowadzenia zmian został uruchomiony skrypt:
```bash
while true; do
  curl -s http://brilliantapp.zad/api/posts/health
  sleep 3
done
```

# 2. Zmiany w plikach konfiguracyjnych
Zmiany dotyczyły Deploymentu backendu i polegały na dodaniu sond monitorujących stan aplikacji:
- livenessProbe – służącej do wykrywania awarii aplikacji i automatycznego restartowania kontenera
- readinessProbe – określającej gotowość poda do obsługi ruchu sieciowego  
Fragment zmodyfikowanej konfiguracji:
```
livenessProbe:
  httpGet:
    path: /api/posts/health
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 15
readinessProbe:
  httpGet:
    path: /api/posts/health
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 10
```
# 3. Ilustracji

# Sondy Kubernetes - uzasadnienia
W konfiguracji backendu zastosowano sondy `readinessProbe` oraz `livenessProbe`.  

Readiness probe została użyta do kontrolowania momentu, w którym backend może bezpiecznie obsługiwać ruch — dopóki aplikacja nie zwróci poprawnej odpowiedzi, Kubernetes nie kieruje do niej żądań. Jest to istotne szczególnie podczas uruchamiania nowych podów oraz w trakcie aktualizacji aplikacji.  

Liveness probe służy do ciągłego sprawdzania, czy aplikacja backendowa działa poprawnie. W przypadku braku odpowiedzi z endpointu zdrowia Kubernetes automatycznie restartuje kontener, co pozwala na samoczynne usuwanie błędów wykonania bez przerywania działania całej usługi.  

Zastosowanie obu sond zwiększa stabilność wdrożenia oraz umożliwia przeprowadzanie aktualizacji aplikacji w sposób bezprzerwowy.
