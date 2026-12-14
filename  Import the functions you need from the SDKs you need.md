// Import the functions you need from the SDKs you need  
import { initializeApp } from "firebase/app";  
import { getAnalytics } from "firebase/analytics";  
// TODO: Add SDKs for Firebase products that you want to use  
// https://firebase.google.com/docs/web/setup#available-libraries  
  
// Your web app's Firebase configuration  
// For Firebase JS SDK v7.20.0 and later, measurementId is optional  
const firebaseConfig = {  
  apiKey: "AIzaSyBDni0yZ_xm9JnHYy81dF75ftJPxXV-prA",  
  authDomain: "azr-reseller-wallet.firebaseapp.com",  
  projectId: "azr-reseller-wallet",  
  storageBucket: "azr-reseller-wallet.firebasestorage.app",  
  messagingSenderId: "877742774229",  
  appId: "1:877742774229:web:ec390705f8861a6b3b0f5c",  
  measurementId: "G-SC7T30XLCR"  
};  
  
**<div id="app"><h1>Reseller Portal</h1></div>।**  
  
// Initialize Firebase  
const app = initializeApp(firebaseConfig);  
const analytics = getAnalytics(app);  
