<template>
  <div>
    <Navbar />

    <!-- HERO -->
    <section
      class="bg-cover bg-center h-[60vh] flex items-center justify-center"
      style="
        background-image: url('https://tse4.mm.bing.net/th/id/OIP.FvRXZwkpco7DphQSiQuV_AHaD0?cb=ucfimg2ucfimg=1&rs=1&pid=ImgDetMain&o=7&rm=3');
      "
    >
      <h1 class="text-5xl font-bold text-white drop-shadow-lg">
        FrozenFresh 
      </h1>
    </section>

    <!-- OVERVIEW -->
    <section class="container mx-auto py-16 px-6">
      <h2 class="text-3xl font-bold mb-6 text-blue-900">Overview</h2>
      <p class="text-lg text-gray-700 leading-relaxed">
        FrozenFresh adalah importir makanan beku yang mengkhususkan dari dalam
        negeri. Kami menyediakan berbagai pilihan makanan beku berkualitas tinggi
        yang siap untuk dinikmati kapan saja. Misi kami adalah memberikan kemudahan.
      </p>
    </section>

    <Footer />
  </div>
</template>

<script setup>
import Footer from "../components/Footer.vue";
import Navbar from "../components/Navbar.vue";
</script>
