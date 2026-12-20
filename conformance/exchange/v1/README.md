<!doctype html>
<html lang="bn">
<meta charset="utf-8">
<title>Mock Account Security Demo</title>
<h2>নিরাপদ লগইন — Mock Demo</h2>
<p>এটি শুধু স্থানীয় শিক্ষামূলক সিমুলেশন; কোনো বাস্তব অ্যাকাউন্ট নয়।</p>

<label>ব্যবহারকারীর নাম <input id="user"></label><br><br>
<label>পাসওয়ার্ড <input id="pass" type="password"></label><br><br>
<label>OTP <input id="otp" inputmode="numeric" placeholder="পাসওয়ার্ডের পর দিন"></label><br><br>
<button onclick="login()">লগইন</button>
<p id="status"></p>

<script>
const demoUser = "demo";
const demoPassword = "SafeDemo!27";
const demoOtp = "246810";
let failures = 0;
let locked = false;
let passwordAccepted = false;

function login() {
  const status = document.getElementById("status");
  if (locked) {
    status.textContent = "অনেকবার ভুল হয়েছে—এই ডেমোতে লগইন সাময়িকভাবে বন্ধ।";
    return;
  }

  if (!passwordAccepted) {
    const user = document.getElementById("user").value;
    const pass = document.getElementById("pass").value;

    if (user !== demoUser || pass !== demoPassword) {
      failures++;
      if (failures >= 3) locked = true;
      status.textContent = locked
        ? "৩ বার ভুল: লগইন সাময়িকভাবে বন্ধ।"
        : `তথ্য মেলেনি। বাকি চেষ্টা: ${3 - failures}`;
      return;
    }

    passwordAccepted = true;
    status.textContent = "পাসওয়ার্ড ঠিক। এখন ডেমো OTP দিন: 246810";
    return;
  }

  if (document.getElementById("otp").value === demoOtp) {
    status.textContent = "সফল! আপনি শুধু mock account-এ ঢুকেছেন।";
  } else {
    status.textContent = "OTP মেলেনি।";
  }
}
</script>
</html>