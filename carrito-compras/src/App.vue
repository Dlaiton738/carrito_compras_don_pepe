<script setup>
import { ref, computed } from "vue";

const productos = ref([
{ id: 1, nombre: 'Arroz 1 kg', precio: 4500, stock: 10, emoji: "🍚" },
{ id: 2, nombre: 'Leche 1 L', precio: 3800, stock: 8, emoji:  "🥛"},
{ id: 3, nombre: 'Queso 250 g', precio: 9200, stock: 3, emoji:"🧀"  },
{ id: 4, nombre: 'Huevos x12', precio: 14000, stock: 2, emoji:"🥚"  },
{ id: 5, nombre: 'Banano', precio: 800, stock: 0, emoji: "🍌" },
{ id: 6, nombre: 'Croissant', precio: 3000, stock: 7, emoji:"🥐" }
]);

const carrito = ref([])

function agregarAlCarrito(producto) {
 
  const productoEnCarrito = carrito.value.find(
    (item) => item.id === producto.id
  );

  if (productoEnCarrito) {
    productoEnCarrito.cantidad++;
  } else {
    carrito.value.push({
      ...producto,
      cantidad: 1
    });
  }
  
  producto.stock--;
}

function eliminarDelCarrito(id) {
  const indice = carrito.value.findIndex(
    (item) => item.id === id
  );

  const productoEliminado = carrito.value[indice];

  const productoOriginal = productos.value.find(
    (p) => p.id === id
  );

  productoOriginal.stock += productoEliminado.cantidad;

  carrito.value.splice(indice, 1);
}

const cantidadArticulos = computed(() => {
  return carrito.value.reduce(
    (total, item) => total + item.cantidad,
    0
  );
});

const subtotal = computed(() => {
  return carrito.value.reduce(
    (total, item) => total + item.precio * item.cantidad,
    0
  );
});

const descuento = computed(() => {
  if (subtotal.value >= 50000) {
    return subtotal.value * 0.10;
  }

  return 0;
});

const totalPagar = computed(() => {
  return subtotal.value - descuento.value;
});
</script>

<template>
  <div class="contenedor">

    <h1 class="titulos">🛒 Tienda Don Pepe</h1>

    <div class="catalogo">
        <div v-for="p in productos" :key="p.id" :class="{ agotado: p.stock === 0 }"">

          <h3>{{ p.emoji }} {{ p.nombre }}</h3>

          <p>Precio: $ {{ p.precio }}</p>

          <p>Stock: {{ p.stock }}</p>

          <p v-if="p.stock === 0" class="texto-agotado">
            Agotado
          </p>

          <button
            @click="agregarAlCarrito(p)"
            :disabled="p.stock === 0"
          >
            Agregar al carrito
          </button>


        </div>
    </div>

    <div class="carrito">
      <h2 class="titulos">🛒 Mi carrito</h2>

      <p v-if="carrito.length === 0">
        Tu carrito está vacío.
      </p>

      <div v-else>
        <div v-for="item in carrito" :key="item.id">
          <h3>{{ item.emoji }} {{ item.nombre }}</h3>
          <p>Precio: $ {{ item.precio }}</p>
          <p>Cantidad: {{ item.cantidad }}</p>
          <p>Subtotal: $ {{ item.precio * item.cantidad }}</p>
          
          <button @click="eliminarDelCarrito(item.id)">
            Eliminar
          </button>
        </div>
      </div>

      <div class="resumen" v-if="carrito.length > 0">
        <h3>📊 Resumen de compra</h3>

        <p>Cantidad de artículos: {{ cantidadArticulos }}</p>

        <p>Subtotal: $ {{ subtotal }}</p>

        <p>Descuento: $ {{ descuento }}</p>

        <h2 class="titulos">Total a pagar: $ {{ totalPagar }}</h2>
      </div>

    </div>

  </div>
</template>

<style scoped>
.contenedor {
  min-height: 100vh;
  background-color: #f8fafc;
  padding: 30px;
  color: #1e293b;
}

.titulos{
  color: #3ad6c4;
}

.catalogo {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
}

.catalogo > div {
  background-color: white;
  padding: 20px;
  border-radius: 12px;
  width: 200px;
  border: 1px solid #e2e8f0;
}

.catalogo > div.agotado {
  background-color: #e5e7eb;
  color: #6b7280;
}

.texto-agotado {
  color: red;
  font-weight: bold;
}

button {
  background-color: #3ad6c4;
  color: white;
  border: none;
  padding: 10px 15px;
  border-radius: 8px;
  cursor: pointer;
  font-weight: bold;
  transition: 0.3s;
}

button:hover {
  background-color: #15803d;
}

button:disabled {
  background-color: #9ca3af;
  cursor: not-allowed;
}
</style>
