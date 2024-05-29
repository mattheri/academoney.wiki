1 - Création du variable **AUTH_SECRET**
Dans terminal: `npx auth secret`  

2- Créer un fichier «.env» avec le contenu:  
```yaml
AUTH_SECRET=<<code retourné par **npx auth secret**>>
API_URL=https://money-pie.fly.dev/api/v1
```

source: https://authjs.dev/guides/environment-variables