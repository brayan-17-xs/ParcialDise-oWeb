<template>
  <div class="millas-wrapper">
    <div class="millas-container">
      <h2>Historial de Millas</h2>

      <div class="filtros">
        <input type="date" v-model="fechaInicio" />
        <input type="date" v-model="fechaFin" />
      </div>

      <div v-if="loading" class="loading">Cargando millas...</div>

      <div v-else class="lista-millas">
        <div
          v-for="(milla, index) in millasFiltradas"
          :key="index"
          class="milla-item"
          :class="{ vencida: haVencido(milla.fechaVencimiento) }"
        >
          <div class="info">
            <h3>{{ obtenerConcepto(milla) }}</h3>
            <p>{{ milla.concepto }}</p>
            <p>{{ milla.fechaAcumulacion }} | {{ milla.fechaVencimiento }}</p>
          </div>

          <div
            class="valor"
            :class="{ positivo: milla.acumulacion === '1', negativo: milla.acumulacion !== '1' }"
          >
            {{ milla.acumulacion === '1' ? '+' : '-' }}{{ milla.millas }} KM
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'MillasView',
  data() {
    return {
      millas: [],
      loading: true,
      fechaInicio: '',
      fechaFin: '',
    };
  },
  computed: {
    millasFiltradas() {
      if (!this.fechaInicio && !this.fechaFin) return this.millas;
      return this.millas.filter((m) => {
        const fecha = new Date(m.fechaAcumulacion);
        const inicio = this.fechaInicio ? new Date(this.fechaInicio) : null;
        const fin = this.fechaFin ? new Date(this.fechaFin) : null;
        return (
          (!inicio || fecha >= inicio) &&
          (!fin || fecha <= fin)
        );
      });
    },
  },
  methods: {
    async obtenerMillas() {
      this.loading = true;
      const cedula = this.$route.params.id;

      try {
        const url = `https://cobuses.com.co/APIV2/model/parcial.php?dato=getmillasxcedula&cedula=${cedula}`;
        const response = await fetch(url);
        const data = await response.json();
        this.millas = Array.isArray(data) ? data : [data];
      } catch (error) {
        console.error(error);
        alert('Error al cargar las millas.');
      } finally {
        this.loading = false;
      }
    },
    obtenerConcepto(milla) {
      if (milla.acumulacion === '1') return 'Acumulación de Millas';
      else if (milla.acumulacion === '2') return 'Compra de Millas';
      else return 'Vencimiento de Millas';
    },
    haVencido(fechaVencimiento) {
      const hoy = new Date();
      const fecha = new Date(fechaVencimiento);
      return fecha < hoy;
    },
  },
  mounted() {
    this.obtenerMillas();
  },
};
</script>

<style scoped>
.millas-wrapper {
  min-height: 100vh;
  background: #eef2f5;
  display: flex;
  justify-content: center;
  align-items: flex-start;
  padding: 40px 0;
}

.millas-container {
  width: 95%;
  max-width: 1100px;
  background: #fff;
  border-radius: 16px;
  padding: 30px 40px;
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.1);
}

h2 {
  margin-bottom: 20px;
  font-size: 28px;
  color: #2c3e50;
}

.filtros {
  display: flex;
  gap: 10px;
  margin-bottom: 25px;
}

.filtros input {
  flex: 1;
  padding: 10px;
  border-radius: 10px;
  border: 1px solid #ccc;
  font-size: 15px;
}

.loading {
  text-align: center;
  color: #666;
  font-size: 18px;
  padding: 40px 0;
}

.lista-millas {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.milla-item {
  background: #fdfdfd;
  border-left: 6px solid #1dbf73;
  border-radius: 12px;
  padding: 15px 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  transition: all 0.3s ease;
}

.milla-item:hover {
  transform: translateY(-2px);
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.08);
}

.milla-item.vencida {
  border-left-color: #e74c3c;
}

.info h3 {
  font-size: 17px;
  color: #222;
  margin-bottom: 4px;
}

.info p {
  color: #666;
  font-size: 14px;
}

.valor {
  font-weight: bold;
  padding: 6px 14px;
  border-radius: 50px;
  font-size: 15px;
  min-width: 80px;
  text-align: center;
}

.valor.positivo {
  background: #1dbf73;
  color: #fff;
}

.valor.negativo {
  background: #e74c3c;
  color: #fff;
}
</style>
