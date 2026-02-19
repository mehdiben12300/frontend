<template>
  <div class="login-screen">
    <div class="login-box">
      <h1 class="logo">KLEOS<span>LABS</span></h1>
      <p class="subtitle">{{ isLogin ? 'Connexion Développeur' : 'Inscription' }}</p>
      
      <form @submit.prevent="valider">
        <input v-if="!isLogin" v-model="prenom" placeholder="Prénom" required />
        <input v-model="email" type="email" placeholder="Email professionnel" required />
        <input v-model="password" type="password" placeholder="Mot de passe" required />
        <button type="submit" class="btn-primary">
          {{ isLogin ? 'Se connecter' : "S'inscrire" }}
        </button>
      </form>
      
      <button class="btn-switch" @click="isLogin = !isLogin">
        {{ isLogin ? "Pas de compte ? Créer un profil" : "Déjà membre ? Se connecter" }}
      </button>
    </div>
  </div>
</template>

<script>
// Mise à jour vers l'URL de ton serveur Express (Port 5000)
const API_URL = 'http://localhost:5000/api/members'

export default {
  emits: ['login-success'],
  data() { 
    return { 
      isLogin: true, 
      email: '', 
      password: '', 
      prenom: '' 
    } 
  },
  methods: {
    async valider() {
      const endpoint = this.isLogin ? '/signin' : '/signup';
      const payload = this.isLogin 
        ? { email: this.email, password: this.password }
        : { prenom: this.prenom, email: this.email, password: this.password };

      try {
        const res = await fetch(`${API_URL}${endpoint}`, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(payload)
        });

        const data = await res.json();

        if (res.ok) {
          if (this.isLogin) {
            // Succès : on transmet l'utilisateur (qui contient maintenant un _id)
            this.$emit('login-success', data.user);
          } else {
            alert("Compte Kleos créé ! Connectez-vous maintenant.");
            this.isLogin = true;
          }
        } else {
          // Affiche le message d'erreur du serveur (ex: "Email déjà utilisé")
          alert(data.message || "Une erreur est survenue");
        }
      } catch (err) {
        alert("Impossible de contacter le serveur (Port 5000)");
      }
    }
  }
}
</script>

<style scoped>
/* Le CSS reste inchangé, il était déjà parfait pour le design Kleos Labs */
.login-screen {
  height: 100vh; width: 100vw; background: #1a1a1a;
  display: flex; align-items: center; justify-content: center;
  position: fixed; top: 0; left: 0;
}
.login-box {
  background: white; padding: 40px; border-radius: 15px;
  width: 350px; text-align: center; box-shadow: 0 10px 30px rgba(0,0,0,0.5);
}
.logo { font-size: 28px; margin: 0; font-weight: 800; }
.logo span { color: #00d4ff; }
.subtitle { color: #888; margin-bottom: 30px; }
form { display: flex; flex-direction: column; gap: 15px; }
input { padding: 12px; border: 1px solid #ddd; border-radius: 8px; font-size: 16px; }
.btn-primary {
  padding: 12px; background: #00d4ff; color: white; border: none;
  border-radius: 8px; font-weight: bold; cursor: pointer; transition: 0.3s;
}
.btn-primary:hover { background: #00b8e6; }
.btn-switch {
  background: none; border: none; color: #00d4ff;
  margin-top: 20px; cursor: pointer; text-decoration: underline;
}
</style>