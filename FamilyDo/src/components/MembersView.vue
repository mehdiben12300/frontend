<template>
  <div class="page">
    <div class="header-section">
      <h2>💻 Développeurs Kleos</h2>
      <p>Gérez les membres de l'équipe et leurs accès.</p>
    </div>

    <form @submit.prevent="save" class="form-container">
      <input 
        v-model="member.prenom" 
        placeholder="Prénom ou Nom Complet" 
        required 
      />
      <input 
        v-model="member.email" 
        type="email" 
        placeholder="Email professionnel" 
        required 
      />
      <input 
        v-if="!idEnCours" 
        v-model="member.password" 
        type="password" 
        placeholder="Mot de passe" 
        required 
      />

      <button type="submit" class="add-btn">
        {{ idEnCours ? 'Modifier' : 'Ajouter' }}
      </button>
      <button v-if="idEnCours" @click="resetForm" type="button" class="cancel-btn">
        Annuler
      </button>
    </form>

    <div class="team-grid">
      <div v-for="m in members" :key="m._id" class="member-card">
        <div class="member-info">
          <div class="avatar">
            {{ m.prenom ? m.prenom.substring(0, 2).toUpperCase() : '??' }}
          </div>
          <div>
            <strong>{{ m.prenom }}</strong>
            <div class="role-badge">{{ m.role }}</div>
            <p>{{ m.email }}</p>
          </div>
        </div>
        <div class="member-actions">
          <button @click="edit(m)" class="edit-btn">✏️</button>
          <button @click="remove(m._id)" class="del-btn">🗑️</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
const URL = 'http://localhost:5000/api/members'

export default {
  data() { 
    return { 
      idEnCours: null, 
      member: { 
        prenom: '', 
        email: '', 
        password: '123456', // Valeur par défaut pour éviter les erreurs backend
        role: 'developer' 
      }, 
      members: [] 
    } 
  },
  methods: {
    async load() { 
      try {
        const res = await fetch(URL); 
        const data = await res.json();
        // Vérification que data est bien la liste de vos membres
        this.members = Array.isArray(data) ? data : [];
      } catch (err) {
        console.error("Erreur de chargement :", err);
      }
    },
    async save() {
      const method = this.idEnCours ? 'PATCH' : 'POST';
      const url = this.idEnCours ? `${URL}/${this.idEnCours}` : `${URL}/signup`; 

      try {
        const response = await fetch(url, {
          method: method,
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(this.member)
        });

        if (response.ok) {
          this.resetForm();
          await this.load(); // Rafraîchit la liste sans recharger la page
        } else {
          alert("Erreur lors de l'enregistrement");
        }
      } catch (err) {
        alert("Serveur inaccessible sur le port 5000");
      }
    },
    edit(m) {
      this.idEnCours = m._id;
      this.member = { 
        prenom: m.prenom, 
        email: m.email, 
        password: m.password || '123456',
        role: m.role || 'developer'
      };
    },
    async remove(id) {
      if (!confirm("Supprimer ce développeur ?")) return;
      try {
        const res = await fetch(`${URL}/${id}`, { method: 'DELETE' });
        if (res.ok) this.load();
      } catch (err) {
        console.error("Erreur suppression :", err);
      }
    },
    resetForm() {
      this.idEnCours = null;
      this.member = { prenom: '', email: '', password: '123456', role: 'developer' };
    }
  },
  mounted() { 
    this.load(); 
  }
}
</script>

<style scoped>
.page { padding: 30px; background: #f4f6f8; min-height: 100vh; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
.header-section { margin-bottom: 25px; }
.header-section h2 { color: #1e293b; margin: 0; }
.header-section p { color: #64748b; font-size: 14px; }

.form-container { 
  display: flex; gap: 10px; background: white; padding: 20px; 
  border-radius: 12px; margin-bottom: 30px; box-shadow: 0 4px 6px rgba(0,0,0,0.02);
}
input { padding: 10px; border: 1px solid #e2e8f0; border-radius: 8px; flex: 1; outline: none; }
input:focus { border-color: #00d4ff; }

.add-btn { background: #00d4ff; color: white; border: none; padding: 10px 20px; border-radius: 8px; font-weight: bold; cursor: pointer; }
.cancel-btn { background: #f1f5f9; border: none; padding: 10px 15px; border-radius: 8px; cursor: pointer; color: #64748b; }

.team-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(300px, 1fr)); gap: 15px; }
.member-card { 
  background: white; padding: 20px; border-radius: 12px; 
  display: flex; justify-content: space-between; align-items: center;
  border: 1px solid #eef2f6; transition: 0.3s ease;
}
.member-card:hover { transform: translateY(-3px); box-shadow: 0 10px 20px rgba(0,0,0,0.05); }

.member-info { display: flex; align-items: center; gap: 15px; }
.avatar { 
  width: 50px; height: 50px; background: #00d4ff; color: white; 
  border-radius: 50%; display: flex; align-items: center; justify-content: center;
  font-weight: bold; font-size: 16px;
}

.role-badge {
  font-size: 10px; background: #f1f5f9; color: #475569;
  padding: 2px 8px; border-radius: 10px; display: inline-block;
  margin-bottom: 4px; text-transform: uppercase;
}

.member-info p { margin: 0; font-size: 13px; color: #94a3b8; }
.member-actions { display: flex; gap: 8px; }
.edit-btn, .del-btn { background: #f8fafc; border: none; padding: 8px; border-radius: 8px; cursor: pointer; }
.del-btn:hover { background: #fee2e2; }
</style>