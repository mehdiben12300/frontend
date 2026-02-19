<template>
  <div class="sidebar">
    <div class="logo">KLEOS<span>LABS</span></div>
    
    <ul class="menu">
      <li @click="$emit('change-view', 'calendar')" :class="{ active: currentView === 'calendar' }">
        <span class="icon">📅</span> Planning
      </li>
      
      <li v-if="isAdmin" @click="$emit('change-view', 'tasks')" :class="{ active: currentView === 'tasks' }">
        <span class="icon">🚀</span> Gérer Projets
      </li>
      
      <li v-if="isAdmin" @click="$emit('change-view', 'members')" :class="{ active: currentView === 'members' }">
        <span class="icon">💻</span> Équipe
      </li>
    </ul>
    
    <div class="footer">
      <button class="logout-btn" @click="declencherDeconnexion">
        <span class="icon">🚪</span> Déconnexion
      </button>
    </div>
  </div>
</template>

<script>
export default {
  props: ['isAdmin', 'currentView'], // Ajout de currentView pour le style "active"
  emits: ['change-view', 'logout'],
  methods: {
    declencherDeconnexion() {
      if(confirm("Voulez-vous vous déconnecter ?")) {
        this.$emit('logout');
      }
    }
  }
}
</script>

<style scoped>
.sidebar {
  width: 260px;
  background: #111827; /* Gris très sombre bleuté pour plus de modernité */
  color: white;
  display: flex;
  flex-direction: column;
  padding: 25px;
  height: 100vh;
  box-sizing: border-box;
  border-right: 1px solid #1f2937;
}

.logo { 
  font-size: 22px; 
  font-weight: 800; 
  margin-bottom: 40px; 
  letter-spacing: 1px;
}
.logo span { color: #00d4ff; }

.menu { list-style: none; padding: 0; flex: 1; display: flex; flex-direction: column; gap: 8px; }

.menu li { 
  padding: 12px 16px; 
  cursor: pointer; 
  border-radius: 10px; 
  transition: all 0.2s ease;
  color: #9ca3af;
  display: flex;
  align-items: center;
  gap: 12px;
  font-weight: 500;
}

.menu li:hover { 
  background: #1f2937; 
  color: white; 
}

.menu li.active {
  background: rgba(0, 212, 255, 0.1);
  color: #00d4ff;
}

.icon { font-size: 18px; }

.footer {
  padding-top: 20px;
  border-top: 1px solid #1f2937;
}

.logout-btn {
  width: 100%;
  background: #ef4444;
  color: white;
  border: none;
  padding: 12px;
  border-radius: 10px;
  cursor: pointer;
  font-weight: 600;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  transition: 0.2s;
}

.logout-btn:hover { background: #dc2626; transform: translateY(-2px); }
</style>