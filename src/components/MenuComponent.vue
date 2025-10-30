<template>
  <header>
    <h1>Menu</h1>
    <nav>
        <ul>
            <li><router-link to="/">Home</router-link></li>
            <li><router-link to="/numerodoble">Doble Sin</router-link></li>
            <li v-for="(num,i) in numeros" :key="i">
                <router-link  :to="'/numerodoble/'+ num">Doble {{ num }}</router-link></li>
          
            
        </ul>
    </nav>
  </header>
</template>

<script>
export default {
    name:'MenuComponent',
    data() {
        return {
            numeros: [3,5,135,7,1,3,7]
        }
    }

}
</script>

<style>

</style>