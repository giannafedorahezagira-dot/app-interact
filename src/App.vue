<template>
  <div class="min-h-screen bg-[#0b7285] text-white flex justify-center">

    <div class="w-full max-w-md p-6">

      <h1 class="text-center text-xl font-bold mb-6">
        🌤 The Local Weather
      </h1>

      <input
        type="text"
        placeholder="Search for a city or area"
        class="w-full p-3 rounded-md text-black mb-6 outline-none"
      />

      <div class="space-y-3">

        <div class="bg-[#0f8aa6] p-4 rounded-md flex justify-between">
          <div>
            <p class="font-bold">Ohio</p>
            <p class="text-sm opacity-70">Ohio</p>
          </div>
          <p>69°</p>
        </div>

        <div class="bg-[#0f8aa6] p-4 rounded-md flex justify-between">
          <div>
            <p class="font-bold">Cleveland</p>
            <p class="text-sm opacity-70">Ohio</p>
          </div>
          <p>77°</p>
        </div>

        <div class="bg-[#0f8aa6] p-4 rounded-md flex justify-between">
          <div>
            <p class="font-bold">New York</p>
            <p class="text-sm opacity-70">New York</p>
          </div>
          <p>81°</p>
        </div>

        <div class="bg-[#0f8aa6] p-4 rounded-md flex justify-between">
          <div>
            <p class="font-bold">Boston</p>
            <p class="text-sm opacity-70">Massachusetts</p>
          </div>
          <p>80°</p>
        </div>

      </div>

    </div>
  </div>
</template>