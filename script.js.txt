function login() {
    const username = document.getElementById("username").value;
    const password = document.getElementById("password").value;
    const errorMsg = document.getElementById("errorMsg");

    // Demo credentials
    if (username === "student" && password === "12345") {
        alert("Login successful!");
        errorMsg.textContent = "";
    } else {
        errorMsg.textContent = "Invalid Student ID or Password";
    }
}
