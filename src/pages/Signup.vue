<template>
  <div class="min-h-full flex items-center justify-center bg-blue-100 py-25 pb-8"
       style="font-family: 'Prompt', sans-serif;">

    <div class="w-full max-w-md bg-white p-8 rounded-2xl shadow-lg">
      <div class="text-center mb-6">
        <h1 class="text-2xl font-bold text-gray-800">Sign Up</h1>
        <p class="text-blue-500 text-sm">
          Please fill in the form below to create an account.
        </p>
      </div>

      <form @submit.prevent="signup" class="space-y-4">

        <div>
          <label class="text-gray-700 font-medium">First Name</label>
          <input v-model="form.fname" type="text" required
            class="w-full mt-1 px-3 py-2 border rounded-lg" />
        </div>

        <div>
          <label class="text-gray-700 font-medium">Last Name</label>
          <input v-model="form.lname" type="text" required
            class="w-full mt-1 px-3 py-2 border rounded-lg" />
        </div>

        <div>
          <label class="text-gray-700 font-medium">Username</label>
          <input v-model="form.username" type="text" required
            class="w-full mt-1 px-3 py-2 border rounded-lg" />
        </div>

        <div>
          <label class="text-gray-700 font-medium">Password</label>
          <input v-model="form.password" type="password" required
            class="w-full mt-1 px-3 py-2 border rounded-lg" />
        </div>

        <div>
          <label class="text-gray-700 font-medium">Role</label>
          <select v-model="form.role"
            class="w-full mt-1 px-3 py-2 border rounded-lg">
            <option value="user">User</option>
            <option value="admin">Admin</option>
          </select>
        </div>

        <div>
          <label class="text-gray-700 font-medium">Avatar</label>
          <input type="file" @change="handleFile" />
        </div>

        <button type="submit"
          class="w-full py-2 bg-blue-500 text-white rounded-lg">
          Sign Up
        </button>

        <p class="text-sm text-center">
          ถ้ามีบัญชีแล้ว?
          <router-link to="/login" class="text-blue-600">เข้าสู่ระบบ</router-link>
        </p>

      </form>
    </div>
  </div>

  <footer class="bg-white text-center py-4 text-gray-500 text-sm mt-8">
    © 2025 วิทยาลัยเทคนิคขอนแก่น — ระบบประเมินบุคลากร
  </footer>
</template>

<script>
export default {
  name: "SignUp",
  data() {
    return {
      form: {
        fname: "",
        lname: "",
        username: "",
        password: "",
        avatar: null,
        role: "user",
      },
    };
  },
  methods: {
    handleFile(e) {
      this.form.avatar = e.target.files[0];
    },

    async signup() {
      const formData = new FormData();
      Object.keys(this.form).forEach(key => {
        if (this.form[key]) {
          formData.append(key, this.form[key]);
        }
      });

      try {
        const res = await fetch("http://localhost:3000/signup", {
          method: "POST",
          body: formData,
        });

        const text = await res.text();

        let data;
        try {
          data = JSON.parse(text);
        } catch {
          console.error("Not JSON:", text);
          throw new Error("Server error");
        }

        if (!res.ok) {
          alert(data.message || "Signup failed");
          return;
        }

        alert("Signup successful!");

        this.form = {
          fname: "",
          lname: "",
          username: "",
          password: "",
          avatar: null,
          role: "user",
        };

      } catch (err) {
        console.error(err);
        alert("Error connecting to server");
      }
    }
  }
};
</script>
