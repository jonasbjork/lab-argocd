# Övning 2: CI/CD integration med ArgoCD

## GitOps

- Traditionell CI/CD

```plain
Git Push -> CI bygger image -> CI driftsätter i kluster
```

- GitOps CI/CD

```plain
Git Push -> CI bygger image -> CI uppdaterar Git -> ArgoCD driftsätter
```

Fördelen med GitOps är: Git är sanningen - *source of truth*, vi får spårbarhet som visar vem som gjort vad när - *audit trail* och vi får möjligheten att snabbt backa våra driftsättningar - *rollback capability*.

## Förberedelser

- Du skall ha gjort, och förstått, övning 1.
- Du skall ha ett GitHub eller GitLab konto.
- Du skall ha tillgång till att publicera container images på ett Container Registry, som quay.io, DockerHub eller GitHub.
- Du skall skapa en GitHub *token* för att kunna uppdatera Git från CI.

## Del 1: Skapa Application Repository

1. Skapa ett repository på GitHub: *demo-python-app*. Välj att göra det *Public* och att den skall skapa en README-fil.
2. Klona repositoryt till din egen dator (byt ut jonas till ditt eget GitHub namn):

```bash
$ cd ~
$ git clone git@github.com:jonas/demo-python-app.git
$ cd demo-python-app
```

Skapa filen `app.py`:

```python
from flask import Flask
import os

app = Flask(__name__)

VERSION = os.getenv('APP_VERSION', '1.0.0')

@app.route('/')
def hello():
  return f'''
    <html>
      <body style="font-family: Arial; padding: 50px;">
      <h1>Demo Python App</h1>
      <p>Version: {VERSION}</p>
      <p>GitOps CI/CD Demo with ArgoCD</p>
      </body>
    </html>
  '''

@app.route('/health')
def health():
  return {'status': 'healthy', 'version': VERSION}

if __name__ == '__main__':
  app.run(host='0.0.0.0', port=8080)
```

Skapa filen `requirements.txt`:

```text
Flask==3.1.2
gunicorn==23.0.0
```

Skapa filen `Containerfile`:

```dockerfile
FROM python:3.12-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
ENV APP_VERSION=1.0.0
EXPOSE 8080
CMD ["gunicorn", "--bind", "0.0.0.0:8080", "app:app"]
```

Testa att bygga container image lokalt:

```bash
$ podman build -t demo-python-app:test -f Containerfile .
$ podman run -p 8080:8080 -e APP_VERSION=1.0.0-test demo-python-app:test
```

Öppna en ny terminal och testa applikationen:

```bash
$ curl localhost:8080
$ curl localhost:8080/health
```

Stäng ner applikationen i den andra terminalen (där du startade den) genom att trycka på CTRL+C.

Nu skapar vi en commit och pushar till GitHub:

```bash
$ git add app.py requirements.txt Containerfile
$ git commit -m "Initial Python app"
$ git push origin main
```

Applikationen är klar, nu går vi vidare till konfiguration.

## Del 2: Skapa Manifest Repository

> [!IMPORTANT]
> Detta är inte samma github-repository som vi byggde vår Python applikation i. Här skapar vi ett nytt repository som ska innehålla vår konfiguration.

1. Logga in på ditt GitHub konto och skapa repositoryt `demo-python-app-config`. Gör det publikt och välj att skapa en README-fil.
2. Klona repositoryt till din lokala dator, byt ut *jonas* till ditt användarnamn på GitHub:

```bash
$ cd ~
$ git clone git@github.com:jonas/demo-python-app-config.git
$ cd demo-python-app-config
```

Skapa katalogen `k8s`:

```bash
$ mkdir -p k8s
```

Skapa filen `k8s/deployment.yaml`:

> Viktigt! Byt ut `quay.io/jonas/demo-python-app` till ditt faktiska container registry. Om du inte vet detta än så gör det inget. Du kan komma tillbaka och ändra det senare, när du satt upp container registryt.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: python-app
  labels:
    app: python-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: python-app
  template:
    metadata:
      labels:
        app: python-app
    spec:
      containers:
        - name: python-app
          image: quay.io/jonas/demo-python-app:1.0.0
          ports:
          - containerPort: 8080
          env:
          - name: APP_VERSION
            value: "1.0.0"
          livenessProbe:
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 10
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 5
          resources:
            requests:
              memory: "128Mi"
              cpu: "100m"
            limits:
              memory: "256Mi"
              cpu: "200m"
```

Skapa filen `k8s/service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: python-app
  labels:
    app: python-app
spec:
  type: ClusterIP
  ports:
    - port: 8080
      targetPort: 8080
      protocol: TCP
      name: http
  selector:
    app: python-app
```

Skapa filen `k8s/route.yaml`:

```yaml
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: python-app
  labels:
    app: python-app
spec:
  to:
    kind: Service
    name: python-app
  port:
    targetPort: http
```

När filerna är klara commitar vi dem till gitrepot:

```bash
$ git add k8s/
$ git commit -m "Add manifests"
$ git push origin main
```

## Del 3: Container Registry

Du kan använda vilket container registry du vill, här kommer vi gå genom hur du gör med quay.io.

1. Använd en webbläsare för att gå till [quay.io](https://quay.io)
2. Skapa konto om du inte redan har. Logga in om du har konto.
3. När du är inloggad kommer du se **Create New Registry** uppe till höger på sidan. Klicka på den.
4. Fyll i *demo-python-app* i rutan där du skall ange namn på repositoryt. Välj *Public* och klicka sedan på **Create Public Repository**.
5. Klicka på ditt namn högst upp till höger på sidan. Välj sedan *Account Settings*.
6. På sidan som kommer fram har du tre ikoner till vänster. Klicka på den i mitten, som ser ut som en robot.
7. Klicka på **Create Robot Account** för att skapa ett robot account.
8. Välj ett namn på robot account: *demopythonapp* . Notera att det inte går att använda mellanslag eller minustecken i namnet.
9. I fältet för description skriver du in *demo-python-app* . Klicka sedan på **Create robot account**.
10. Markera *demo-python-app* repositoryt och välj sedan Permission: *Write*. Klicka sedan på **Add Permissions**.
11. Klicka på ditt robot account namn. Kopiera användarnamnet och token från sidan, sedan kan du klicka på **X**.

Nu skall du skapa en secret som innehåller uppgifterna för ditt robot account. Secreten skall skapas i det project i OpenShift där du jobbar.

```bash
$ oc create secret docker-registry quay-secret \
  --docker-server=quay.io \
  --docker-username=DITT_USERNAME \
  --docker-password=DIN_TOKEN
secret/quay-secret created
```

Nu länkar vi secreten så OpenShift förstår att det är den vi skall använda när vi gör en *pull*.

```bash
$ oc secrets link default quay-secret --for=pull
```

Ditt container registry är nu förberett.

## Del 4: GitHub Actions CI Pipeline

Nu går vi tillbaka till `demo-python-app` repositoryt. Det kan vara utmanande att hålla reda på vilket som är vilket, se till att vara noggrann så du är i rätt repository när du gör ändringar.

```bash
$ cd ~/demo-python-app
$ mkdir -p .github/workflows
```

Skapa filen `.github/workflows/ci-cd.yaml`:

> `IMAGE_NAME` Se till att ändra *kurs* till ditt användarnamn på quay! Det är inte robot account, utan ditt användarnamn du skall använda.
> `CONFIG_REPO` Se till att ändra *jonasbjork* till ditt användarnamn på GitHub.

[](ci-cd.yaml)

Nu behöver vi konfigurera lite i GitHub. Vi börjar med att skapa en GitHub token.

1. Logga in på GitHub i din webbläsare.
2. Klicka på din avatar högst upp till höger på sidan.
3. Välj *Settings* i menyn som kommer fram.
4. Skrolla långt ned på sidan som öppnas. Längst ned i den vänstra menyn hittar du *Developer settings*, klicka på den.
5. Klicka på *Personal access tokens* och sedan *Tokens (classic)*.
6. Klicka på **Generate new token** och välj *Generate new token (classic)*
7. Skriv *demo-python-app* i fältet *Note* så kommer du ihåg varför den här existerar.
8. Välj expiration, 30 dagar räcker.
9. Klicka i rutan vid *repo*, alla valen i repo skall markeras.
10. Skrolla längst ned på sidan och klicka på **Generate token**.
11. Kopiera din token (i det gröna fältet). Spara undan, du kan aldrig visa den igen!

Nu skall vi sätta upp secrets i `demo-python-app` repositoryt. Öppna det i din webbläsare.

1. Klicka på fliken **Settings**
2. I den vänstra menyn väljer du **Secrets and variables** och sedan **Actions**
3. Klicka på den gröna knappen **New repository secret**
4. Name: QUAY_USERNAME, Secret: username du fick från quay, exempel jonasbjork+demopythonapp. Klicka på **Add secret**
5. Klicka på **New repository secret** igen
6. Name: QUAY_PASSWORD, Secret: kopiera in det långa lösenordet du fick från quay. Klicka på **Add secret**
7. Klicka på **New repository secret** igen
8. Name: GIT_TOKEN, Secret: den token du precis skapade ovanför. Klicka på **Add secret**

Nu har det blivit dags att lägga till [](ci-cd.yaml) workflowen och pusha till GitHub.

```bash
$ git add .github/workflows/ci-cd.yaml
$ git commit -m "Add CI/CD pipeline"
$ git push origin main
```

GitHub Actions (pipelinen) kommer köras automatiskt och är allt korrekt uppsatt kommer GitHub Actions bygga en container image, publicera den på Quay och göra en uppdatering i `demo-python-app-config` repositoryt!

## Del 5: Skapa ArgoCD Application

I `demo-python-app`-repositoryt skapar du filen [](python-app-argocd.yaml):

> Byt ut URLen i `.spec.source.repoURL` till din egen. Ändra `.spec.destination.namespace` till namnet på ditt namespace.

> [!IMPORTANT]
> I filen [](python-app-argocd.yaml) ska du också byta ut `DITT_NAMESPACE_HAR` till namnet på ditt OpenShift Project eller Kubernetes Namespace. Du får fram det med kommandot `oc project -q` .

Kör `oc apply`:

```bash
$ oc apply -f python-app-argocd.yaml
```

För att se om det fungerat:

```bash
$ oc get pods
$ oc get deployment python-app
```

Använd kommandot `oc get route` för att få fram URL till applikationen och kör sedan `curl`:

```bash
$ curl ROUTE_URL
$ curl ROUTE_URL/health
```

Du kan också logga in på ArgoCD i webbläsaren och se din applikation där.

## Del 6: Testa hela flödet

Nu går vi till `demo-python-app`-repositoryt på vår dator igen. Kör `git pull` där för att vara säker på att du är helt uppdaterad.

Öppna filen `app.py` och gå ner med markören så du hamnar mellan `def health()`-blocket och raden med `if __name__`, alltså den tomma raden mellan dem. Skapa en tom rad efter `return {'status':`-raden och skriv sedan in följande:

```python
@app.route('/info')
def info():
  return {
    'app': 'Demo Python App',
    'version': VERSION,
    'message': 'CI/CD with GitOps!'
  }
```

Skapa en tom rad mellan `}` på sista raden här ovanför och raden `if __name__` i filen.

Spara filen. Starta den lokalt med `python app.py` och öppna en ny terminal där du skriver `curl localhost:8080/info` för att se att det fungerar. Avsluta applikationen med CTRL+C.

När allt fungerar skapar vi en commit och pushar:

```bash
$ git add app.py
$ git commit -m "added info"
$ git push
```

Gå nu till GitHub repositoryt och klicka på fliken **Actions**. Se att Workflow körs. Vårt workflow:

- Bygger container image
- Pushar container image med en ny tag till Quay
- Uppdaterar `demo-python-app-config` repositoryt

Om du hinner så kan du se när ArgoCD rullar ut de nya förändringarna, och de nya poddarna:

```bash
$ oc rollout status deployment/python-app
$ oc get pods
```

Testa också med `curl`, ROUTE_URL får du fram med `oc get route`:

```bash
$ curl ROUTE_URL/
$ curl ROUTE_URL/health
$ curl ROUTE_URL/info
```

Nu skall du se den nya versionen med ett högre versionsnummer.

## Del 7: Följa historiken för Audit Trail

Gå in i ditt lokala `demo-python-app-config`-repository och kör en `git pull` för att se till att du är uppdaterad.

```bash
$ cd ~/demo-python-app-config
$ git pull
```

För att se historiken med commits:

```bash
$ git log --oneline
```

För att se vad som ändrats i varje commit:

```bash
$ git log -p k8s/deployment.yaml
```

Vill du se hur filen såg ut vid en specifik commit?

```bash
$ git log --oneline
df456c4 (HEAD -> main, origin/main, origin/HEAD) \
  Update image to 1.0.5-74d02de
0f49181 fix
605ffbf fix
62f908e Update image to 1.0.4-f354354
905a03b Add manifests
aa768c8 Initial commit
$ git show 0f49181:k8s/deployment.yaml
```

Ovanför valde vi att titta på hur filen såg ut i commit `0f49181`.

Om du vill se ändringarna i ArgoCD klickar du på de tre prickarna vid applikationen och väljer *History and rollback*.

Varenda förändring, varenda deployment är dokumenterad i Git. Vi kan alltså spåra alla ändringar som gjorts.

## Del 8: Rollback via Git

Säg att den senaste versionen vi deployade har en bugg, vi behöver rulla tillbaka (rollback) till den tidigare versionen.

Börja med att visa vilken version som körs just nu:

```bash
$ curl ROUTE_URL/health
{"status":"healthy","version":"1.0.5-74d02de"}
```

Gå in i ditt lokala repository för config, kör en git pull för att uppdatera:

```bash 
$ cd ~/demo-python-app-config
$ git pull
```

Visa de fem senaste commitsen:

```bash
$ git log --oneline -5
```

Ångra den senaste commiten:

```bash
$ git revert HEAD --no-edit
```

Kör push:

```bash
$ git push
```

Vänta en liten stund, så ArgoCD hinner med att reagera. Kör sedan en `curl` igen:

```bash
$ curl ROUTE_URL/health
{"status":"healthy","version":"1.0.4-f354354"}
```

ArgoCD har alltså helt automatiskt:

- Upptäckt att vi gjort en ändring.
- Synkat tillbaka den gamla versionen.
- Låtit OpenShift rulla tillbaka till den gamla versionen.

## Utmaningar

För dig som vill jobba vidare med detta:

1. **Multi-stage build:** Skapa en `Containerfile` med multi-stage build och kör den genom pipeline.
2. **Semantic versioning:** Använd git tags för versioner istället för build numbers.
3. **Blue-Green deployment:** Implementera lösningen med två deployments.
4. Undersök **Self-Healing** och **prune**. Ändra antalet replicas direkt i klustret och observera vad som händer. Ta sedan bort `Route`-manifestet ur Git och pusha. Vad händer? Notera skillnaden mellan *self-healing* och *prune*.
5. Flytta inställningar till en `ConfigMap`. Låt Python-applikationen visa ett meddelande från en miljövariabel. Hantera meddelandet i en `ConfigMap` som versionshanteras tillsammans med manifesten.
6. Lägg till **tester** i CI-steget. Skriv tester för `/` och `/health`. Kör dem i din pipeline före bygge och publicering. Inför sedan ett avsiktligt fel och se hur felet stoppar publiceringen av applikationen.
7. Gör en studiekamrat till collaborator i ditt applikations-repo och ställ till det för varandra. Felsök och laga!

## Reflektion

I den här övningen har vi använt:

- **Separation of concerns:** CI bygger, CD driftsätter
- **Git som source of truth:** Alla konfigurationsändringar sker i git.
- **Audit trail:** Historiken i git visar varenda ändring och deploy vi gjort.
- **Rollback capability:** Genom att göra en revert i git får vi en automatisk rollback på vår applikation.
- **Security:** Vi lagrar våra credentials i secrets, inte i kod.
