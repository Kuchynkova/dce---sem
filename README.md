# Programátorské kartičky

Jednoduchá webová aplikace pro procvičování základů programování pomocí
flashcards. Uživatel může zobrazit otázku, odkrýt odpověď, přejít na další
kartičku a přidat vlastní kartičku uloženou do databáze.

## Spuštění pomocí Dockeru (Docker Compose)

### Požadavky

- Docker Desktop nebo Docker Engine s příkazem `docker compose`

### Start aplikace

V kořenovém adresáři projektu spusťte:

```bash
docker compose up -d
```

Služby využívají připravené obrazy (`:v1`) z GitHub Container Registry (`ghcr.io/kuchynkova/`) a jsou odděleny do sítí `front-tier` a `back-tier`.

Po dokončení spuštění je aplikace dostupná na:

- webové rozhraní: <http://localhost:8080>
- backend API: <http://localhost:5005/api/flashcards>

Při prvním spuštění se vytvoří PostgreSQL databáze a idempotentní inicializační kontejner ji naplní základními kartičkami. Data se ukládají do Docker volume `db_data`, takže zůstávají zachována i po zastavení kontejnerů.

### Ukončení aplikace

```bash
docker compose down
```

Pro úplné odstranění databáze včetně uložených kartiček použijte:

```bash
docker compose down -v
```

## Nasazení na Kubernetes (Minikube)

### Požadavky

- Nainstalované nástroje `minikube` a `kubectl`
- Spuštěný Docker

### 1. Spuštění clusteru a zapnutí Ingressu

Spusťte lokální cluster se 4 uzly a aktivujte Ingress controller:

```bash
minikube start -n 4
minikube addons enable ingress
```

### 2. Nasazení manifestů

Aplikujte všechny manifesty ze složky `kubernetes/`:

```bash
kubectl apply -f kubernetes/
```

Stav podů a jejich rozložení napříč uzly ověříte příkazem:

```bash
kubectl get pods -o wide
```

Pody `postgresqldb`, `backend` (2 repliky) a `frontend` (2 repliky) přejdou do stavu `Running`, jednorázová inicializační úloha `db-setup` do stavu `Completed`.

### 3. Zpřístupnění aplikace

Na Windows s Docker driverem otevřete v samostatném terminálu síťový tunel (nechává se běžet na pozadí):

```bash
minikube tunnel
```

Ingress následně směruje požadavky pod jednou adresou:

- webové rozhraní: <http://localhost>
- backend API: <http://localhost/api/flashcards>

Data databáze jsou uložena v `PersistentVolumeClaim` (`postgres-pvc`), takže přežijí smazání databázového podu i uspání clusteru.

### 4. Uspání a odstranění clusteru

Pro pozastavení clusteru se zachováním konfigurace a dat:

```bash
minikube stop
```

Pro kompletní smazání clusteru včetně uložených dat:

```bash
minikube delete
```

## Funkce

- načtení kartiček z PostgreSQL databáze,
- zobrazení a skrytí odpovědi,
- procházení kartiček pomocí tlačítka **Další otázka**,
- přidání vlastní kartičky s otázkou, odpovědí a kategorií.

## API

- `GET /api/flashcards` – vrátí všechny kartičky,
- `POST /api/flashcards` – vytvoří kartičku.

Příklad těla požadavku `POST`:

```json
{
  "question": "Co vypíše funkce print()?",
  "answer": "Vypíše hodnotu na obrazovku.",
  "category": "Python"
}
```

## Struktura projektu

- `src/frontend/` – HTML a JavaScript webového rozhraní,
- `src/backend/` – Flask API,
- `src/setup/` – SQL skripty pro vytvoření a naplnění databáze,
- `kubernetes/` – Kubernetes manifesty (`ConfigMap`, `Secret`, `PersistentVolumeClaim`, `Deployment`, `Service`, `Job`, `Ingress`),
- `docker-compose.yml` – definice databáze, backendu, frontendu, inicializace a sítí,
- `Dockerfile.*` – definice obrazů publikovaných v `ghcr.io/kuchynkova/`.