# Övning 1: Enkel Deployment med GitOps

## Förberedelser

- [ ] ArgoCD är installerat och tillgängligt.
- [ ] Du har ett GitHub eller GitLab konto där du har lagt upp din ssh-nyckel.
- [ ] Kommandot `oc` är installerad på din dator.
- [ ] Du har tillgång till ett project i OpenShift.

## Del 1: Skapa Git Repository med Manifest

### Steg 1: Skapa repository på GitHub

1. Gå till [github.com](https://github.com) och skapa ett nytt repository:
	* Namn: *demo-argocd*
	* Visibility: markera *Public*
	* Markera: *Add a README file*
	* Klicka på *Create Repository*
2. Klona repot till din lokala dator, byt ut *example* till ditt användarnamn på GitHub:

```sh
$ cd ~
$ git clone git@github.com:example/demo-argocd.git
$ cd demo-argocd
```

### Steg 2: Skapa manifest

I vårt lokala git repository (steg 1 ovanför) skall vi skapa en enkel deployment av webbservern Nginx. Vi börjar med att skapa katalogen `k8s`, den kan egentligen heta vad som helst men *k8s* är vanligt för manifest-filer.

```sh
$ mkdir k8s
$ cd k8s
```

> Notera att du inte skall köra `oc apply` på dessa manifest än!

Skapa filen `deployment.yaml` (byt ut *jonas* till ditt namn):

```yaml
apiVersion: apps/v1                                                       
kind: Deployment                                                          
metadata:                                                                 
  name: jonas-nginx-demo                                                        
  labels:                                                                 
    app: jonas-nginx-demo                                                       
spec:                                                                     
  replicas: 2                                                             
  selector:                                                               
    matchLabels:                                                          
      app: jonas-nginx-demo                                                     
  template:                                                               
    metadata:                                                             
      labels:                                                             
        app: jonas-nginx-demo                                                   
    spec:                                                                 
      containers:                                                         
        - name: nginx                                                       
          image: quay.io/kurs/demoserver-a:latest                                                 
          ports:                                                            
          - containerPort: 5000                                              
          resources:                                                        
            requests:                                                       
              memory: "64Mi"                                                
              cpu: "100m"                                                   
            limits:
              memory: "128Mi"
              cpu: "200m"
```

Skapa filen `service.yaml` (byt ut *jonas* mot ditt eget namn):

```yaml
apiVersion: v1
kind: Service                                                             
metadata:                                                                 
  name: jonas-nginx-demo
  labels:
    app: jonas-nginx-demo
spec:
  type: ClusterIP
  ports:
  - port: 80
    targetPort: 5000
    protocol: TCP
  selector:
    app: jonas-nginx-demo
```

Skapa filen `route.yaml` (byt ut *jonas* mot ditt eget namn):

```yaml
apiVersion: route.openshift.io/v1                                         
kind: Route                                                               
metadata:                                                                 
  name: jonas-nginx-demo                                                        
  labels:                                                                 
    app: jonas-nginx-demo                                                       
spec:                                                                     
  to:                                                                     
    kind: Service                                                         
    name: jonas-nginx-demo                                                      
    weight: 100
```

Slutligen behöver du skapa `rbac.yaml` enligt nedan. Skapa filen i din hemkatalog (den skall inte ligga i gitrepot) och byt ut `DITT_NAMESPACE` till namnet på ditt project. RBAC behövs för att ge ArgoCD rättigheter att göra förändringar i ditt project.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: argocd-app-deployer
  namespace: DITT_NAMESPACE
rules:
- apiGroups: [""]
  resources: ["services"]
  verbs: ["create", "delete", "get", "list", "patch", "update", "watch"]
- apiGroups: ["apps"]
  resources: ["deployments", "statefulsets", "daemonsets"]
  verbs: ["create", "delete", "get", "list", "patch", "update", "watch"]
- apiGroups: ["route.openshift.io"]
  resources: ["routes"]
  verbs: ["create", "delete", "get", "list", "patch", "update", "watch"]
- apiGroups: [""]
  resources: ["configmaps", "secrets"]
  verbs: ["create", "delete", "get", "list", "patch", "update", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: argocd-app-deployer
  namespace: DITT_NAMESPACE
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: argocd-app-deployer
subjects:
- kind: ServiceAccount
  name: openshift-gitops-argocd-application-controller
  namespace: openshift-gitops
```

`rbac.yaml` kör du med `oc apply -f rbac.yaml`, de andra filerna låter du vara så länge.

### Steg 3: Commit och push till Git

Gå nu ur katalogen `k8s` och kika på filerna:

```sh
$ cd ..
$ ls -l k8s/
```

Lägg till filerna i git:

```sh
$ git add k8s/
```

Skapa en commit och pusha sedan:

```sh
$ git commit -m "created nginx deployment, service and route"
$ git push origin main
```

Kontrollera nu att filerna finns i katalogen `k8s/` på din sida på GitHub.

## Del 2: Skapa ArgoCD Application

Nu skall vi skapa en applikation i ArgoCD. Börja med att logga in på ArgoCD med admin-kontot.

> Som tidigare, byt ut *jonas* mot ditt eget namn, och se till att du anger ditt project/namespace korrekt!

1. Öppna ArgoCD WebUI i din webbläsare.
2. Logga in som admin.
3. Klicka på **\+ NEW APP**-knappen
4. Fyll i följande:
	- Application name: *jonas-nginx-demo*
	- Project: *default* (vi har bara detta)
	- Sync Policy: *Manual* (vi börjar med den)
	- Repository URL: *https://github.com/example/demo-argocd.git*
	- Revision: *HEAD*
	- Path: *k8s* (det här är katalogen vi skapade manifesten i)
	- Cluster URL: *https://kubernetes.default.svc*
	- Namespace: *jonas-demo-project* (ditt project!)
5. Gå sedan högst upp på sidan och klicka **Create**
6. Du har skapat din första applikation i ArgoCD och du ser snart att den får en grön kant, vilket betyder att den är healthy.

## Del 3: Sync och Deploy

I ArgoCD WebUI ser du din applikation på dashboarden. Statusen är troligen *Healty, OutOfSync* (grönt + gult). Detta betyder att Git State skiljer sig från Cluster State, vilket innebär att konfigurationen i git repot är inte samma som körs i klustret.

För att synka applikationen klickar du på applikationen, en ny bild öppnas där du ser hur applikationen är uppbyggd. Högt upp på sidan finns en knapp med texten **SYNC**. Klicka på den. Klicka sedan på **SYNCHRONIZE** som dyker upp.

Verifiera nu att allt finns:

```sh
$ oc get pods -n jonas-demo-project
$ oc get deployment jonas-nginx-demo -n jonas-demo-project
$ oc get service jonas-nginx-demo -n jonas-demo-project
$ oc get route jonas-nginx-demo -n jonas-demo-project
```

Använd URL du fick med `get route` för att testa om sidan fungerar:

```sh
$ curl -i http://URL_FRÅN_GET_ROUTE
```

> Du kan också testa den från din egen webbläsare från datorn.

Grattis! Du har driftsatt din första applikation med ArgoCD!

## Del 4: GitOps - Ändra konfiguration via Git

Nu skall vi ändra antalet replicas vi har i applikationen. `oc get pods` bör visa att vi har två stycken *nginx-demo*-poddar igång.

Öppna filen `k8s/deployment.yaml` i gitrepot och gå ner 8-10 rader i filen tills du ser `replicas: 2`, ändra det till `replicas: 4` och spara sedan filen.

Lägg till ändringen i git och pusha ändringarna till GitHub:

```sh
$ git add k8s/deployment.yaml
$ git commit -m "replicas from 2 to 4"
$ git push
```

Gå tillbaka till ArgoCD, nu skall applikationen vara gul igen (OutOfSync). Klicka på appen för att öppna mer  funktioner. Välj fliken **DIFF** och skrolla ner lite så ser du snart skillnaden mellan gitrepot och klustret. ArgoCD har upptäckt att replicas är ändrat.

Stäng ned informationen och klicka på knappen **SYNC** högst upp på sidan. Välj sedan **SYNCHRONIZE**. Vänta en liten stund tills allt är grönt och status är **SYNCED**.

Nu går du tillbaka till terminalen och kör kommandot `oc get pods`, du bör se att du har fyra poddar nu.

## Del 5: Drift Detection

En av de viktigaste principerna när man jobbar med GitOps är att git är sanningen. All konfiguration skall ligga i git och det som inte finns i git skall inte heller finnas i klustret. ArgoCD märker direkt när saker ändrats i gitrepot, som vi såg nyss med replicas. Hur beter den sig om vi ändrar något direkt i klustret? Det skall vi ta reda på nu.

Vi har fyra replicas igång, det är vad som står i vår `deployment.yaml`. Nu ändrar vi det, så vi får två replicas istället:

```sh
$ oc scale deployment jonas-nginx-demo --replicas=2
```

Det tar inte många sekunder innan ArgoCD har upptäckt förändringen och vår applikation är gul igen (OutOfSync). Klicka på **SYNC** och sedan **SYNCHRONIZE** igen, så kommer ArgoCD återställa till fyra replicas (det som står i git).

## Del 6: Automatic Sync (auto-healing)

Visst hade det varit smidigare om ArgoCD hade sett till att synka själv varje gång den upptäcker förändringar? Det kan vi lösa med auto-sync.

1. Klicka på applikationen i ArgoCD WebUI.
2. Gå ner till **SYNC POLICY** och klicka sedan på **ENABLE AUTO-SYNC**.
3. Aktivera (ENABLE) **Prune Resources** och **Self Heal** också.
4. Stäng sedan sidan genom att klicka på krysset högst upp till höger på sidan.

Nu går du in i gitrepot och öppnar filen `k8s/deployment.yaml` igen. Ändra från `replicas: 4` till `replicas: 3`. Spara filen och commit pusha till GitHub:

```sh
$ git add k8s/deployment.yaml
$ git commit -m "from 4 replicas to 3"
$ git push
```

Öppna ArgoCD WebUI igen och titta när ArgoCD upptäcker ändringen och utför förändringen. Det kan ta upp till fem minuter innan något händer, så ha tålamod! Du kommer se hur en av poddarna stängs ned, och det blir tre kvar.

Så nu vet vi att ArgoCD auto-synkar det som kommer in i gitrepot. Vad händer om vi gör ändringen utanför git? Vi ställer in replicas till en:

```sh
$ oc scale deployment jonas-nginx-demo --replicas=1
```

Ganska snabbt upptäcker ArgoCD att klustret inte är i synk med gitrepot och säkerställer att det finns tre poddar, och inte en, körandes.

Self-heal kickar in och återställer automatiskt! Det här kan vara frusterande när man sitter och jobbar med ett kluster. Man tar bort, eller ändrar, resurser och helt plötsligt är de återställda.

## Del 7: Ändra nginx version (Image Update)

I filen `k8s/deployment.yaml` anger vi vilken container image vi vill använda för vår applikation. Runt rad 20 i filen ser vi:

```yaml
image: quay.io/kurs/demoserver-a:latest
```

Nu ändrar vi den raden till:

```yaml
image: quay.io/kurs/demoserver-b:latest
```

> Den skall självklart fortfarande vara indenterad (indragen) i filen, precis som tidigare.

Spara filen och kör git add, commit och push som vanligt:

```sh
$ git add k8s/deployment.yaml
$ git commit -m "changing image to b"
$ git push
```

Eftersom vi har aktiverat auto-sync kommer ArgoCD att automatiskt upptäcka ändringen och synka den nya container imagen. Slutligen kommer en rolling update genomföras med den nya imagefilen. För att se status på rollout kan du köra följande kommando:

```sh
$ oc rollout status deployment/jonas-nginx-demo
```

Genom att gå till URLen (som finns i route) kan du nu se att hemsidan visar "Server B" istället.

## Utmaningar

Om du vill utveckla lite kan du till exempel:

1. Lägga till en ConfigMap som innehåller den `index.html` fil som du vill visa med hemsidan.
2. Lägga till readiness- och livenessprobes.
3. Experimentera med olika CPU och memory limits. Hur  lågt kan du gå innan det slutar fungera?
4. Skapa en till applikation i samma gitrepo. Säg att du vill köra Server A och Server B samtidigt, med olika routes (URL), hur löser du det?

## Rensa upp (om du vill)

När du är klar kan du städa upp efter dig:

```sh
$ oc delete application jonas-nginx-demo -n openshift-gitops
$ oc delete namespace jonas-demo-project
```

## Reflektera

I den här övningen har vi lärt oss flera saker, vad tar du med dig?

- **GitOps princip:** Git är single source of truth
- **Declarative:** Vi beskriver önskat tillstånd, inte steg
- **Drift detection:** ArgoCD upptäcker manuella ändringar
- **Self-healing:** Auto-sync återställer till Git state
- **Audit trail:** All Git history = deployment history    

