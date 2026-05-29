<script lang="ts">
  function loginHandler(event: SubmitEvent) {
    event.preventDefault();
    // const form = event.target as HTMLFormElement;
    // const username = (form.username as HTMLInputElement).value;
    // const password = (form.password as HTMLInputElement).value;
    console.log('Login button clicked');
    // console.log('Username:', username);
    // console.log('Password:', password);
  }
</script>

<form on:submit={loginHandler}>
  <label for="username">Username:</label>
  <input type="text" id="username" name="username" placeholder="Enter Username" required />
  
  <label for="email">Email:</label>
  <input type="email" id="email" name="email" placeholder="Enter Email" minlength="7" required  />

  <label for="password">Password:</label>
  <input type="password" id="password" name="password" placeholder="Enter Password" minlength="8" required />

  <button type="submit">Login</button>
</form>

<style>
    form {
        display: flex;
        flex-direction: column;
        width: 300px;
        margin: 0 auto;
        text-align: left;
    }
    
    label {
        margin-top: 10px;
    }
    
    input {
        padding: 5px;
        margin-top: 5px;
    }
    
    button {
        margin-top: 15px;
        padding: 10px;
        background-color: #ff3e00;
        color: white;
        border: none;
        cursor: pointer;
    }
    
    button:hover {
        background-color: #e63900;
    }
</style>

