# 🔧 Comment accéder à votre service Kubernetes

## ⚠️ Problème rencontré
Avec le driver Docker sur Windows, `minikube service --url` crée un tunnel temporaire qui se ferme dès que vous appuyez sur Ctrl+C ou fermez le terminal.

## ✅ 3 Solutions pour accéder à votre API

---

### **Méthode 1 : Garder le terminal ouvert (RECOMMANDÉ pour les screenshots)**

1. **Ouvrez un PREMIER terminal** et lancez :
```bash
cd C:\Users\ELITEBOOK\Desktop\TP33\demo-k8s
.\minikube.exe service demo-k8s-service -n lab-k8s --url
```

2. **NE FERMEZ PAS ce terminal !** Il affichera une URL comme `http://127.0.0.1:XXXXX`

3. **Ouvrez un DEUXIÈME terminal** et testez avec l'URL affichée :
```bash
curl http://127.0.0.1:XXXXX/api/hello
```

> 📸 **Pour le screenshot** : Prenez une capture montrant les DEUX terminaux côte à côte.

---

### **Méthode 2 : Utiliser kubectl port-forward**

Dans un terminal :
```bash
kubectl port-forward -n lab-k8s service/demo-k8s-service 8080:8080
```

Puis dans un autre terminal :
```bash
curl http://localhost:8080/api/hello
```

---

### **Méthode 3 : Accès direct via Minikube IP + NodePort**

1. Récupérez l'IP de Minikube :
```bash
.\minikube.exe ip
```

2. Utilisez cette IP avec le NodePort 30080 :
```bash
curl http://<MINIKUBE_IP>:30080/api/hello
```

Exemple si l'IP est `192.168.49.2` :
```bash
curl http://192.168.49.2:30080/api/hello
```

---

## 🎯 Méthode recommandée pour vos screenshots

**Utilisez la Méthode 1** car elle montre bien le fonctionnement de `minikube service`.

### Étapes détaillées :

1. **Terminal 1** (à gauche de votre écran) :
```bash
cd C:\Users\ELITEBOOK\Desktop\TP33\demo-k8s
.\minikube.exe service demo-k8s-service -n lab-k8s --url
```
→ Laissez ce terminal ouvert !

2. **Terminal 2** (à droite de votre écran) :
```bash
# Remplacez XXXXX par le port affiché dans Terminal 1
curl http://127.0.0.1:XXXXX/api/hello
```

3. **Résultat attendu** :
```json
{"message":"Hello from ConfigMap in Kubernetes","status":"OK"}
```

---

## 🐛 Si ça ne marche toujours pas

Vérifiez que les pods sont bien prêts :
```bash
kubectl get pods -n lab-k8s
```

Vous devez voir `READY 1/1` et `STATUS Running`.

Si les pods ne sont pas prêts, attendez encore 30 secondes et réessayez.
