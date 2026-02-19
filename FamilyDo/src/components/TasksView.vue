<template>
  <div class="page">
    <div class="header-section">
      <h2>🚀 Gestion des Projets Kleos</h2>
      <p>Créez et assignez des missions à votre équipe.</p>
    </div>

    <div class="form-container">
      <input v-model="n.titre" placeholder="Nom du projet..." />
      <input type="date" v-model="n.date" />
      <input type="date" v-model="n.deadline" />
      
      <select v-model="n.memberId">
        <option value="">Choisir un développeur</option>
        <option v-for="m in membres" :key="m._id" :value="m._id">
          {{ m.prenom }} {{ m.nom }}
        </option>
      </select>
      
      <button @click="ajouter" class="add-btn">Lancer</button>
    </div>

    <div class="table-card">
      <table class="kleos-table">
        <thead>
          <tr>
            <th>Projet</th>
            <th>Assigné à</th>
            <th>Période</th>
            <th>État</th> 
            <th>Actions</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="p in projets" :key="p._id" :class="{ 'row-finished': p.statut === 'termine' }">
            <td class="project-name">{{ p.titre }}</td>
            <td class="dev-name">{{ p.memberId?.prenom || 'Non assigné' }}</td>
            <td class="dates">{{ p.date }} ➔ {{ p.deadline }}</td>
            
            <td>
              <span 
                :class="['status-badge', p.statut]" 
                @click="toggleStatus(p)"
                style="cursor: pointer;"
              >
                {{ p.statut === 'termine' ? 'Terminé' : 'En cours' }}
              </span>
            </td>

            <td class="actions">
              <button @click="supprimer(p._id)" class="del-btn">🗑️</button>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<script>
const API_BASE = 'http://localhost:5000/api'

export default {
  data() {
    return {
      projets: [], 
      membres: [],
      n: { titre: '', date: '', deadline: '', memberId: '', statut: 'en-cours' }
    }
  },
  methods: {
    // Convertit YYYY-MM-DD (format input) en MM/DD/YYYY (format ton calendrier)
    formatDateForDB(dateStr) {
      if (!dateStr) return '';
      const [y, m, d] = dateStr.split('-');
      return `${m}/${d}/${y}`;
    },

    async charger() {
      try {
        // Chargement des membres pour le SELECT
        const resM = await fetch(`${API_BASE}/members`);
        const dataM = await resM.json();
        this.membres = Array.isArray(dataM) ? dataM : (dataM.members || []);

        // Chargement des tâches pour le TABLEAU
        const resT = await fetch(`${API_BASE}/tasks`);
        this.projets = await resT.json();
      } catch (err) {
        console.error("Erreur API:", err);
      }
    },

    async ajouter() {
      if(!this.n.titre || !this.n.memberId || !this.n.date) return alert("Champs manquants");
      
      const payload = {
        ...this.n,
        date: this.formatDateForDB(this.n.date),
        deadline: this.formatDateForDB(this.n.deadline)
      };

      try {
        await fetch(`${API_BASE}/tasks`, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(payload)
        });
        this.n = { titre: '', date: '', deadline: '', memberId: '', statut: 'en-cours' };
        this.charger();
      } catch (err) {
        alert("Erreur ajout");
      }
    },

    async toggleStatus(p) {
      const nouveauStatut = p.statut === 'en-cours' ? 'termine' : 'en-cours';
      await fetch(`${API_BASE}/tasks/${p._id}`, {
        method: 'PATCH',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ statut: nouveauStatut })
      });
      this.charger();
    },

    async supprimer(id) {
      if(!confirm("Supprimer ?")) return;
      await fetch(`${API_BASE}/tasks/${id}`, { method: 'DELETE' });
      this.charger();
    }
  },
  mounted() {
    this.charger();
  }
}
</script>

<style scoped>
.page { padding: 30px; background: #f4f6f8; min-height: 100vh; }
.header-section { margin-bottom: 25px; }
.header-section h2 { margin: 0; color: #1e293b; }
.header-section p { color: #64748b; font-size: 14px; }

.form-container { 
  display: flex; gap: 10px; background: white; padding: 20px; 
  border-radius: 12px; margin-bottom: 30px; box-shadow: 0 4px 6px rgba(0,0,0,0.02); 
}

input, select { 
  padding: 10px; border: 1px solid #e2e8f0; border-radius: 8px; flex: 1; outline: none; 
}

.add-btn { 
  background: #00d4ff; color: white; border: none; padding: 10px 25px; 
  border-radius: 8px; font-weight: bold; cursor: pointer; 
}

.table-card { background: white; border-radius: 12px; overflow: hidden; box-shadow: 0 4px 6px rgba(0,0,0,0.02); }
.kleos-table { width: 100%; border-collapse: collapse; }
.kleos-table th { background: #f8fafc; padding: 15px; text-align: left; color: #94a3b8; font-size: 11px; text-transform: uppercase; }
.kleos-table td { padding: 15px; border-bottom: 1px solid #f1f5f9; font-size: 14px; }

.project-name { font-weight: 700; color: #1e293b; }
.dates { font-family: monospace; color: #94a3b8; }

.status-badge { 
  padding: 4px 10px; border-radius: 20px; font-size: 11px; font-weight: 700; 
}
.status-badge.en-cours { background: #e0f7ff; color: #0099cc; }
.status-badge.termine { background: #f1f5f9; color: #94a3b8; }

.row-finished .project-name { text-decoration: line-through; opacity: 0.5; }
.del-btn { background: #fff1f1; border: none; padding: 8px; border-radius: 6px; cursor: pointer; }
</style>