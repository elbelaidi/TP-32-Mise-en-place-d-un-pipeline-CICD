# Guide de Configuration Jenkins

## 📋 Table des Matières
1. [Installation de Jenkins](#1-installation-de-jenkins)
2. [Configuration des Outils](#2-configuration-des-outils)
3. [Configuration SonarQube](#3-configuration-sonarqube)
4. [Configuration GitHub](#4-configuration-github)
5. [Création du Job Pipeline](#5-création-du-job-pipeline)
6. [Vérification](#6-vérification)

---

## 1. Installation de Jenkins

### 1.1 Téléchargement
- Accéder à [jenkins.io/download](https://www.jenkins.io/download/)
- Télécharger l'installateur Windows (jenkins-setup.exe)

### 1.2 Installation
1. Lancer l'installateur en tant qu'administrateur
2. Choisir "LocalSystem" comme type de service
3. Spécifier le port (par défaut 8080)
4. Indiquer le chemin du JDK 17
5. Terminer l'installation

### 1.3 Accès à Jenkins
- URL : `http://localhost:8080`
- Mot de passe initial : dans le fichier `C:\Program Files\Jenkins\secrets\initialAdminPassword`

---

## 2. Configuration des Outils

### 2.1 Accéder à la Configuration
Aller dans : **Administrer Jenkins → Tools**

### 2.2 Configuration JDK
```
Section : JDK
- Nom : jdk17
- Chemin JAVA_HOME : C:\Program Files\Java\jdk-17
```

### 2.3 Configuration Maven
```
Section : Maven
- Nom : maven
- Installation automatique : Cocher
  ou
- Chemin local : C:\Program Files\Apache\maven
```

### 2.4 Configuration SonarQube Scanner
```
Section : SonarQube Scanner
- Nom : sonar-scanner
- Installation automatique : Cocher
  ou
- Chemin local : C:\SonarScanner
```

---

## 3. Configuration SonarQube

### 3.1 Démarrer SonarQube
```bash
docker compose -f sonarqube-compose.yml up -d
```

### 3.2 Créer les Projets SonarQube

1. Accéder à **http://localhost:9999**
2. Se connecter (admin/admin par défaut)
3. Créer le projet **car** :
   - Administration → Projects → Create Project
   - Nom : `car`
   - Clé : `car`
   - Générer un token : `car-sonar-token`

4. Créer le projet **client** :
   - Administration → Projects → Create Project
   - Nom : `client`
   - Clé : `client`
   - Générer un token : `client-sonar-token`

### 3.3 Configurer les Credentials Jenkins

1. **Administrer Jenkins → Security → Credentials**
2. Scope : Global
3. Ajouter :
   - ID : `sonar-car-token`
   - Secret : Token du projet car
   
   - ID : `sonar-client-token`
   - Secret : Token du projet client

### 3.4 Configurer SonarQube Servers

Aller dans : **Administrer Jenkins → System**

```
Section : SonarQube servers

Serveur 1 (Car) :
- Nom : SonarQube-Car
- URL : http://localhost:9999
- Server authentication token : sonar-car-token

Serveur 2 (Client) :
- Nom : SonarQube-Client
- URL : http://localhost:9999
- Server authentication token : sonar-client-token
```

---

## 4. Configuration GitHub

### 4.1 Configurer les Credentials GitHub

1. **Administrer Jenkins → Security → Credentials**
2. Scope : Global
3. Ajouter :
   - Kind : Username with password
   - Username : Votre nom d'utilisateur GitHub
   - Password : Token d'accès personnel GitHub
   - ID : `github-credentials`

### 4.2 Configurer GitHub dans Jenkins

Aller dans : **Administrer Jenkins → System**

```
Section : GitHub
- Cocher : Add GitHub Server
- Name : GitHub
- API URL : https://api.github.com
- Credentials : github-credentials
```

### 4.3 Configurer le Webhook GitHub

1. Créer un tunnel Ngrok :
```batch
ngrok http http://localhost:8080
```

2. Copier l'URL Ngrok (ex: `https://xxxx.ngrok-free.app`)

3. Dans GitHub :
   - Ouvrir le dépôt → Settings → Webhooks
   - Add webhook
   - **Payload URL** : `https://<URL_NGROK>/github-webhook/`
   - **Content type** : `application/json`
   - **Events** : "Just the push event"
   - Activer le webhook

---

## 5. Création du Job Pipeline

### 5.1 Créer le Job

1. **Tableau de bord → Nouvel Item**
2. Nom : `cicd-microservices`
3. Type : **Pipeline**
4. Cliquer sur OK

### 5.2 Configuration du Job

**Général** :
```
- Description : Pipeline CI/CD pour microservices
- Cocher : GitHub project
  URL : https://github.com/lachgar/jenkins2.git
```

**Build Triggers** :
```
- Cocher : GitHub hook trigger for GITScm polling
```

**Pipeline** :
```
- Definition : Pipeline script
- Script : [Coller le contenu du Jenkinsfile]
```

### 5.3 Sauvegarder

Cliquer sur **Sauvegarder**

---

## 6. Vérification

### 6.1 Lancer un Build Manuel

1. Ouvrir le job `cicd-microservices`
2. Cliquer sur **Build Now**
3. Vérifier :
   - Stage "Cloner le dépôt" : succès
   - Stage "Build" : succès pour tous les services
   - Stage "SonarQube Analysis" : succès
   - Stage "Docker Compose" : succès

### 6.2 Vérifier SonarQube

1. Accéder à http://localhost:9999
2. Vérifier les projets car et client
3. Confirmer la présence d'analyses récentes

### 6.3 Vérifier Docker

```bash
docker ps
# Devrait afficher les conteneurs des microservices
```

### 6.4 Tester le Webhook

```bash
# Faire une modification
echo "Test webhook" >> README.md
git add README.md
git commit -m "Test webhook"
git push
```

**Résultat attendu** : Jenkins lance automatiquement un nouveau build

---

## 📋 Checklist de Configuration

- [ ] Jenkins installé et accessible sur http://localhost:8080
- [ ] JDK 17 configuré dans Jenkins
- [ ] Maven configuré dans Jenkins
- [ ] SonarQube Scanner configuré dans Jenkins
- [ ] SonarQube démarré (http://localhost:9999)
- [ ] Projets SonarQube créés (car et client)
- [ ] Tokens SonarQube générés
- [ ] Credentials Jenkins créés
- [ ] SonarQube Servers configurés dans Jenkins
- [ ] Ngrok configuré et tunnel créé
- [ ] Webhook GitHub configuré
- [ ] Job Pipeline créé
- [ ] Build manuel réussi
- [ ] Déclenchement par push fonctionne

---

## 🔧 Commandes de Diagnostic

```bash
# Vérifier les conteneurs Docker
docker ps

# Vérifier le port Jenkins
netstat -ano | findstr :8080

# Voir les logs Jenkins
docker logs jenkins jenkins 2>&1

# Vérifier Ngrok
curl http://localhost:4040/api/tunnels
```

---

## ⚠️ Problèmes Courants

### Problème : "Java not found"
**Solution** : Vérifier JAVA_HOME et le chemin JDK dans Jenkins Tools

### Problème : "Maven not found"
**Solution** : Vérifier l'installation Maven dans Jenkins Tools

### Problème : "SonarQube connection failed"
**Solution** : Vérifier que SonarQube est démarré et que l'URL est correcte

### Problème : "Webhook failed"
**Solution** : Vérifier l'URL Ngrok et la configuration du webhook GitHub

### Problème : "Docker access denied"
**Solution** : Vérifier les permissions Docker de l'utilisateur Jenkins

