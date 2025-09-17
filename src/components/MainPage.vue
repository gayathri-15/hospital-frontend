<template>
  <div class="form-container">
    <h2>Tellapur Hospital</h2>
    <form @submit.prevent="saveName">
      
      <!-- Patient Name -->
      <div class="form-group">
        <label>Patient Name <span class="required">*</span></label>
        <input v-model="patientname" type="text" placeholder="Enter your Name" />
      </div>

      <!-- Address -->
      <div class="form-group">
        <label>Address <span class="required">*</span></label>
        <input v-model="address" type="text" placeholder="Enter your Address" />
      </div>

      <!-- Phone Number -->
      <div class="form-group">
        <label>Phone Number <span class="required">*</span></label>
        <input v-model="phoneno" type="text" placeholder="Enter your Phone Number" />
      </div>

      <!-- Memo Photo Front -->
      <div class="form-group">
        <label>Memo Photo Front <span class="required">*</span></label>
        <input type="file" @change="onFileChangeFront" />
      </div>

      <!-- Memo Photo Back -->
      <div class="form-group">
        <label>Memo Photo Back <span class="required">*</span></label>
        <input type="file" @change="onFileChangeBack" />
      </div>

      <!-- Buttons -->
      <div class="button-group">
        <button type="submit">Save</button>
        <button type="button" @click="downloadExcel">Download Excel</button>
      </div>

    </form>
  </div>
</template>

<script>
export default {
  name: "PatientForm",
  data() {
    return {
      patientname: "",
      address: "",
      phoneno: "",
      photoFront: "",
      photoBack: "",
      users: []
    };
  },
  methods: {
    onFileChangeFront(event) {
      this.photoFront = event.target.files[0];
    },
    onFileChangeBack(event) {
      this.photoBack = event.target.files[0];
    },
    async saveName() {
      // Validation
      if (!this.patientname || !this.address || !this.phoneno || !this.photoFront || !this.photoBack) {
        alert("Please fill all required fields and upload photos!");
        return;
      }

      // Use FormData to send files
      const formData = new FormData();
      formData.append("patientname", this.patientname);
      formData.append("address", this.address);
      formData.append("phoneno", this.phoneno);
      formData.append("photoFront", this.photoFront);
      formData.append("photoBack", this.photoBack);

      await fetch("http://localhost:5000/api/users/add", {
        method: "POST",
        body: formData,
      });
      alert("saved successfully")
      // Clear form
      this.patientname = "";
      this.address = "";
      this.phoneno = "";
      this.photoFront = "";
      this.photoBack = "";

      this.loadUsers();
    },
    downloadExcel() {
      window.open("http://localhost:5000/api/users/export");
    },
    async loadUsers() {
      const res = await fetch("http://localhost:5000/api/users/list");
      const data = await res.json();
      this.users = data;
    }
  },
  mounted() {
    this.loadUsers();
  }
};
</script>

<style scoped>
.form-container {
  max-width: 600px;
  margin: 30px auto;
  padding: 20px;
  border-radius: 10px;
  background: #f8f8f8;
  box-shadow: 0px 0px 10px rgba(0,0,0,0.1);
}

h2 {
  text-align: center;
  margin-bottom: 25px;
}

.form-group {
  display: flex;
  flex-direction: column;
  margin-bottom: 15px;
}

label {
  font-weight: bold;
  margin-bottom: 5px;
}

.required {
  color: red;
}

input[type="text"], input[type="file"] {
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 5px;
}

.button-group {
  display: flex;
  justify-content: space-between;
  margin-top: 20px;
}

button {
  padding: 10px 20px;
  border: none;
  background-color: #007bff;
  color: white;
  font-weight: bold;
  border-radius: 5px;
  cursor: pointer;
}

button:hover {
  background-color: #0056b3;
}
</style>
