<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ParkShare Pakistan | Find & Rent Parking</title>
<meta name="description" content="Find, rent and share private parking spaces in Islamabad, Pakistan. Book car and bike parking by hour, day or month.">
<style>
:root {
  --green:#087c58;
  --dark:#12372e;
  --light:#eaf6f0;
  --orange:#f5a623;
  --text:#24352e;
  --muted:#718078;
  --white:#fff;
}
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:Arial,sans-serif;background:#f7faf8;color:var(--text)}
button,input,select,textarea{font:inherit}
button{cursor:pointer}
header{
 background:white;padding:17px 6%;display:flex;align-items:center;
 justify-content:space-between;gap:20px;position:sticky;top:0;z-index:10;
 box-shadow:0 2px 12px #102d2010
}
.logo{font-size:25px;font-weight:800;color:var(--green)}
.logo span{color:var(--orange)}
nav{display:flex;gap:25px;align-items:center}
nav a{text-decoration:none;color:var(--text);font-weight:600;font-size:14px}
.btn{border:0;border-radius:9px;padding:12px 19px;font-weight:700}
.primary{background:var(--green);color:white}
.primary:hover{background:#056345}
.secondary{background:var(--light);color:var(--green)}
.hero{
 padding:85px 7%;background:linear-gradient(110deg,#0c4635ed,#087c58d9),
 url('https://images.unsplash.com/photo-1506521781263-d8422e82f27a?w=1800') center/cover;
 color:white;text-align:center
}
.hero h1{font-size:48px;line-height:1.15;margin-bottom:17px}
.hero p{font-size:17px;color:#e2f4eb;margin-bottom:30px}
.search-box{
 max-width:950px;margin:auto;background:white;border-radius:15px;
 padding:17px;display:grid;grid-template-columns:1.2fr 1fr 1fr auto;gap:12px;
 box-shadow:0 12px 35px #001c1233
}
.field{text-align:left}
.field label{display:block;color:#68766f;font-size:12px;font-weight:700;margin-bottom:8px}
.field input,.field select,.form-control{
 width:100%;padding:13px;border:1px solid #dce7e0;border-radius:8px;
 outline:none;background:white;color:var(--text)
}
.field input:focus,.field select:focus,.form-control:focus{border-color:var(--green)}
.search-box button{align-self:end;padding:14px 23px}
.section{padding:65px 7%}
.section-heading{display:flex;justify-content:space-between;align-items:center;gap:15px;margin-bottom:28px}
.section-heading h2{font-size:29px;color:var(--dark)}
.muted{color:var(--muted);font-size:14px}
.areas{display:grid;grid-template-columns:repeat(4,1fr);gap:18px}
.area{
 background:white;border-radius:13px;overflow:hidden;box-shadow:0 3px 15px #153d2410;
 cursor:pointer;transition:.2s
}
.area:hover,.parking-card:hover{transform:translateY(-4px)}
.area img{width:100%;height:145px;object-fit:cover}
.area div{padding:15px}
.area h3{font-size:17px;margin-bottom:5px}
.parking-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:22px}
.parking-card{
 background:white;border-radius:14px;overflow:hidden;
 box-shadow:0 4px 18px #173d2410;transition:.2s
}
.parking-card img{width:100%;height:190px;object-fit:cover}
.card-content{padding:19px}
.card-content h3{font-size:18px;margin:9px 0}
.tag{display:inline-block;background:#e7f6ee;color:#087c58;padding:6px 10px;border-radius:20px;font-size:11px;font-weight:bold}
.price{color:var(--green);font-size:21px;font-weight:800;margin:13px 0}
.price small{font-size:12px;color:var(--muted);font-weight:400}
.card-bottom{display:flex;justify-content:space-between;align-items:center;gap:10px}
.card-bottom button{padding:10px 14px}
.features{display:grid;grid-template-columns:repeat(3,1fr);gap:25px}
.feature{background:white;border-radius:13px;padding:28px;box-shadow:0 3px 15px #173d2410}
.feature .emoji{font-size:32px;margin-bottom:15px}
.feature h3{margin-bottom:9px}
.cta{background:var(--dark);color:white;text-align:center;padding:55px 20px}
.cta h2{font-size:30px;margin-bottom:12px}
.cta p{color:#d5e6dd;margin-bottom:20px}
footer{background:#102d25;color:#d8e8df;padding:40px 7%}
.footer-grid{display:grid;grid-template-columns:2fr 1fr 1fr;gap:30px}
footer h3{color:white;margin-bottom:13px}
footer p,footer a{font-size:13px;color:#c2d5ca;line-height:2;text-decoration:none}
footer a{display:block}
.modal{
 display:none;position:fixed;inset:0;background:#0009;z-index:30;
 align-items:center;justify-content:center;padding:15px
}
.modal.show{display:flex}
.modal-box{
 background:white;border-radius:15px;padding:25px;width:100%;max-width:520px;
 max-height:90vh;overflow:auto;position:relative
}
.modal-box h2{margin-bottom:17px;color:var(--dark)}
.close{position:absolute;right:18px;top:14px;border:0;background:none;font-size:25px}
.form-group{margin-bottom:14px}
.form-group label{display:block;font-size:13px;font-weight:bold;margin-bottom:7px}
.form-control{padding:12px}
.form-submit{width:100%;margin-top:8px}
.notice{padding:13px;background:#fff6df;border-radius:9px;font-size:12px;color:#72551d;margin:14px 0}
.empty{text-align:center;background:white;padding:35px;border-radius:12px;color:var(--muted);grid-column:1/-1}
#message{position:fixed;bottom:20px;right:20px;background:#12372e;color:white;padding:15px 20px;border-radius:9px;display:none;z-index:50;max-width:320px}
@media(max-width:850px){
 .areas{grid-template-columns:repeat(2,1fr)}
 .parking-grid{grid-template-columns:repeat(2,1fr)}
 .search-box{grid-template-columns:1fr 1fr}
 .features{grid-template-columns:1fr 1fr}
 nav{gap:12px}
}
@media(max-width:600px){
 header{padding:14px 5%;flex-wrap:wrap}
 nav{width:100%;justify-content:space-between;overflow:auto}
 nav a{font-size:12px;white-space:nowrap}
 .hero{padding:60px 5%}
 .hero h1{font-size:34px}
 .section{padding:45px 5%}
 .areas,.parking-grid,.features{grid-template-columns:1fr}
 .search-box{grid-template-columns:1fr}
 .search-box button{width:100%}
 .section-heading h2{font-size:23px}
 .footer-grid{grid-template-columns:1fr}
}
</style>
</head>
<body>

<header>
 <a href="#" class="logo" style="text-decoration:none">Park<span>Share</span></a>
 <nav>
  <a href="#home">Home</a>
  <a href="#parking">Find Parking</a>
  <a href="#how">How It Works</a>
  <a href="#contact">Contact</a>
  <button class="btn primary" onclick="openAddModal()">+ List Your Space</button>
 </nav>
</header>

<section class="hero" id="home">
 <h1>Find Parking.<br>Share Your Space.</h1>
 <p>Discover convenient private parking in Islamabad, Pakistan.</p>

 <div class="search-box">
  <div class="field">
   <label>LOCATION / AREA</label>
   <select id="searchArea">
    <option value="">All Islamabad</option>
    <option>Blue Area</option><option>F-6 Markaz</option>
    <option>F-7 Markaz</option><option>F-10 Markaz</option>
    <option>G-8 Markaz</option><option>I-8 Markaz</option>
    <option>G-11 Markaz</option><option>DHA Islamabad</option>
    <option>Bahria Town</option>
   </select>
  </div>
  <div class="field">
   <label>VEHICLE TYPE</label>
   <select id="searchVehicle">
    <option value="">All Vehicles</option>
    <option>Car</option><option>Bike</option>
   </select>
  </div>
  <div class="field">
   <label>BOOKING TYPE</label>
   <select id="searchDuration">
    <option value="">Any Duration</option>
    <option>Hourly</option><option>Daily</option><option>Monthly</option>
   </select>
  </div>
  <button class="btn primary" onclick="searchParking()">Search</button>
 </div>
</section>

<section class="section">
 <div class="section-heading">
  <div><h2>Explore Islamabad</h2><p class="muted">Find parking in popular areas.</p></div>
 </div>
 <div class="areas">
  <div class="area" onclick="chooseArea('Blue Area')">
   <img src="https://images.unsplash.com/photo-1480714378408-67cf0d13bc1b?w=600" alt="Blue Area city parking">
   <div><h3>Blue Area</h3><p class="muted">Business & offices</p></div>
  </div>
  <div class="area" onclick="chooseArea('F-7 Markaz')">
   <img src="https://images.unsplash.com/photo-1519608487953-e999c86e7455?w=600" alt="F7 Markaz">
   <div><h3>F-7 Markaz</h3><p class="muted">Shopping & restaurants</p></div>
  </div>
  <div class="area" onclick="chooseArea('F-10 Markaz')">
   <img src="https://images.unsplash.com/photo-1449824913935-59a10b8d2000?w=600" alt="F10 Markaz">
   <div><h3>F-10 Markaz</h3><p class="muted">Commercial area</p></div>
  </div>
  <div class="area" onclick="chooseArea('F-6 Markaz')">
   <img src="https://images.unsplash.com/photo-1519501025264-65ba15a82390?w=600" alt="F6 Markaz">
   <div><h3>F-6 Markaz</h3><p class="muted">Markets & local visitors</p></div>
  </div>
 </div>
</section>

<section class="section" id="parking" style="background:#eef6f1">
 <div class="section-heading">
  <div><h2>Available Parking Spaces</h2><p class="muted" id="resultCount">Explore private parking listings in Islamabad.</p></div>
  <button class="btn secondary" onclick="resetSearch()">Reset Filters</button>
 </div>
 <div class="parking-grid" id="parkingGrid"></div>
</section>

<section class="section" id="how">
 <div class="section-heading">
  <div><h2>How ParkShare Works</h2><p class="muted">Simple parking for everyone.</p></div>
 </div>
 <div class="features">
  <div class="feature"><div class="emoji">🔎</div><h3>Find a Space</h3><p class="muted">Search available parking spaces in your preferred Islamabad area.</p></div>
  <div class="feature"><div class="emoji">📅</div><h3>Book Your Parking</h3><p class="muted">Choose hourly, daily or monthly parking according to your needs.</p></div>
  <div class="feature"><div class="emoji">💰</div><h3>Earn From Your Space</h3><p class="muted">List your authorized private parking space and receive booking requests.</p></div>
 </div>
</section>

<section class="cta">
 <h2>Have an Empty Parking Space?</h2>
 <p>Turn your unused private parking space into extra income.</p>
 <button class="btn primary" onclick="openAddModal()">List Your Parking Space</button>
</section>

<footer id="contact">
 <div class="footer-grid">
  <div><h3 class="logo" style="color:white">Park<span>Share</span></h3><p>Pakistan's private parking marketplace. Starting in Islamabad.</p></div>
  <div><h3>Quick Links</h3><a href="#home">Home</a><a href="#parking">Find Parking</a><a href="#how">How It Works</a></div>
  <div><h3>Our Location</h3><p>Islamabad, Pakistan</p><p>Currency: PKR (Rs.)</p><p>Support: Add your contact email</p></div>
 </div>
 <p style="margin-top:30px;border-top:1px solid #ffffff25;padding-top:20px">© 2026 ParkShare Pakistan. All rights reserved.</p>
</footer>

<!-- ADD PARKING MODAL -->
<div class="modal" id="addModal">
 <div class="modal-box">
  <button class="close" onclick="closeModal('addModal')">×</button>
  <h2>List Your Parking Space</h2>
  <form id="addForm">
   <div class="form-group"><label>Parking Title</label><input class="form-control" name="title" required placeholder="e.g. Secure Covered Parking"></div>
   <div class="form-group"><label>Area</label>
    <select class="form-control" name="area" required>
     <option value="">Select area</option>
     <option>Blue Area</option><option>F-6 Markaz</option><option>F-7 Markaz</option>
     <option>F-10 Markaz</option><option>G-8 Markaz</option><option>I-8 Markaz</option>
     <option>G-11 Markaz</option><option>DHA Islamabad</option><option>Bahria Town</option>
    </select>
   </div>
   <div class="form-group"><label>Vehicle Type</label><select class="form-control" name="vehicle"><option>Car</option><option>Bike</option></select></div>
   <div class="form-group"><label>Parking Rate</label><input class="form-control" type="number" name="price" min="1" required placeholder="Price in PKR"></div>
   <div class="form-group"><label>Rate Type</label><select class="form-control" name="duration"><option>Hourly</option><option>Daily</option><option>Monthly</option></select></div>
   <div class="form-group"><label>Full Address</label><input class="form-control" name="address" required placeholder="Street, sector, Islamabad"></div>
   <div class="form-group"><label>Owner Name</label><input class="form-control" name="owner" required></div>
   <div class="form-group"><label>Pakistan Mobile Number</label><input class="form-control" name="phone" required placeholder="+92 3XX XXXXXXX"></div>
   <div class="notice">Only privately owned or properly authorized parking spaces are allowed. Listing does not automatically verify ownership.</div>
   <button class="btn primary form-submit">Submit Parking Listing</button>
  </form>
 </div>
</div>

<!-- BOOKING MODAL -->
<div class="modal" id="bookingModal">
 <div class="modal-box">
  <button class="close" onclick="closeModal('bookingModal')">×</button>
  <h2>Request a Parking Booking</h2>
  <div id="bookingDetails" class="notice"></div>
  <form id="bookingForm">
   <input type="hidden" name="parkingId">
   <div class="form-group"><label>Your Name</label><input class="form-control" name="name" required></div>
   <div class="form-group"><label>Mobile Number</label><input class="form-control" name="phone" required placeholder="+92 3XX XXXXXXX"></div>
   <div class="form-group"><label>Booking Date</label><input class="form-control" type="date" name="date" id="bookingDate" required></div>
   <div class="form-group"><label>Booking Duration</label><select class="form-control" name="duration"><option>Hourly</option><option>Daily</option><option>Monthly</option></select></div>
   <div class="form-group"><label>Vehicle Registration (optional)</label><input class="form-control" name="registration" placeholder="ABC-123"></div>
   <div class="notice">This demo submits a booking request only. No payment will be collected.</div>
   <button class="btn primary form-submit">Confirm Booking Request</button>
  </form>
 </div>
</div>

<div id="message"></div>

<script>
const sampleListings = [
 {id:1,title:"Secure Covered Car Parking",area:"Blue Area",vehicle:"Car",price:150,duration:"Hourly",address:"Blue Area, Islamabad",owner:"ParkShare Demo",phone:"+92 300 1234567",image:"https://images.unsplash.com/photo-1590674899484-d5640e854abe?w=800"},
 {id:2,title:"Private Office Parking",area:"F-7 Markaz",vehicle:"Car",price:1200,duration:"Daily",address:"F-7 Markaz, Islamabad",owner:"ParkShare Demo",phone:"+92 300 1234567",image:"https://images.unsplash.com/photo-1506521781263-d8422e82f27a?w=800"},
 {id:3,title:"Monthly Bike Parking",area:"F-10 Markaz",vehicle:"Bike",price:1800,duration:"Monthly",address:"F-10 Markaz, Islamabad",owner:"ParkShare Demo",phone:"+92 300 1234567",image:"https://images.unsplash.com/photo-1485965120184-e220f721d03e?w=800"},
 {id:4,title:"Open Private Parking",area:"F-6 Markaz",vehicle:"Car",price:100,duration:"Hourly",address:"F-6 Markaz, Islamabad",owner:"ParkShare Demo",phone:"+92 300 1234567",image:"https://images.unsplash.com/photo-1549317661-bd32c8ce0db2?w=800"},
 {id:5,title:"Secure Bike Space",area:"G-8 Markaz",vehicle:"Bike",price:800,duration:"Daily",address:"G-8 Markaz, Islamabad",owner:"ParkShare Demo",phone:"+92 300 1234567",image:"https://images.unsplash.com/photo-1558981806-ec527fa84c39?w=800"},
 {id:6,title:"Private Monthly Car Space",area:"I-8 Markaz",vehicle:"Car",price:12000,duration:"Monthly",address:"I-8 Markaz, Islamabad",owner:"ParkShare Demo",phone:"+92 300 1234567",image:"https://images.unsplash.com/photo-1590674899484-d5640e854abe?w=800"}
];

function getListings(){
 try {
  const custom=JSON.parse(localStorage.getItem("parkshare_listings")||"[]");
  return [...custom,...sampleListings];
 } catch(e){return sampleListings}
}
function money(n){return "Rs. "+Number(n).toLocaleString("en-PK")}
function showMessage(msg){
 const el=document.getElementById("message");
 el.textContent=msg;el.style.display="block";
 setTimeout(()=>el.style.display="none",3500);
}
function renderListings(data=getListings()){
 const grid=document.getElementById("parkingGrid");
 document.getElementById("resultCount").textContent=data.length+" parking spaces found";
 if(!data.length){grid.innerHTML='<div class="empty">No parking spaces found. Try changing your filters.</div>';return}
 grid.innerHTML=data.map(p=>`
 <article class="parking-card">
  <img src="${p.image}" alt="${escapeHTML(p.title)}" onerror="this.src='https://images.unsplash.com/photo-1506521781263-d8422e82f27a?w=800'">
  <div class="card-content">
   <span class="tag">${escapeHTML(p.vehicle)} PARKING</span>
   <h3>${escapeHTML(p.title)}</h3>
   <p class="muted">📍 ${escapeHTML(p.area)}, Islamabad</p>
   <p class="muted">${escapeHTML(p.duration)} booking available</p>
   <div class="price">${money(p.price)} <small>/ ${p.duration.toLowerCase()}</small></div>
   <div class="card-bottom">
    <span class="muted">Private listing</span>
    <button class="btn primary" onclick="openBooking(${Number(p.id)})">Book Now</button>
   </div>
  </div>
 </article>`).join("");
}
function escapeHTML(s){
 return String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
}
function searchParking(){
 const area=document.getElementById("searchArea").value;
 const vehicle=document.getElementById("searchVehicle").value;
 const duration=document.getElementById("searchDuration").value;
 const data=getListings().filter(p=>
  (!area||p.area===area)&&(!vehicle||p.vehicle===vehicle)&&(!duration||p.duration===duration)
 );
 renderListings(data);
 document.getElementById("parking").scrollIntoView({behavior:"smooth"});
}
function chooseArea(area){
 document.getElementById("searchArea").value=area;
 searchParking();
}
function resetSearch(){
 document.getElementById("searchArea").value="";
 document.getElementById("searchVehicle").value="";
 document.getElementById("searchDuration").value="";
 renderListings();
}
function openAddModal(){document.getElementById("addModal").classList.add("show")}
function closeModal(id){document.getElementById(id).classList.remove("show")}
function openBooking(id){
 const p=getListings().find(x=>x.id===id);
 if(!p)return;
 document.querySelector('#bookingForm [name="parkingId"]').value=id;
 document.getElementById("bookingDetails").textContent=p.title+" | "+p.area+" | "+money(p.price)+" per "+p.duration.toLowerCase();
 document.getElementById("bookingDate").min=new Date().toISOString().split("T")[0];
 document.getElementById("bookingModal").classList.add("show");
}
document.getElementById("addForm").addEventListener("submit",function(e){
 e.preventDefault();
 const f=new FormData(this);
 const phone=f.get("phone").trim();
 if(!/^\+?92[\s-]?3\d{2}[\s-]?\d{7}$/.test(phone)){
  showMessage("Please enter a valid Pakistan mobile number, e.g. +92 300 1234567");
  return;
 }
 const item={
  id:Date.now(),title:f.get("title"),area:f.get("area"),vehicle:f.get("vehicle"),
  price:Number(f.get("price")),duration:f.get("duration"),address:f.get("address"),
  owner:f.get("owner"),phone:phone,
  image:"https://images.unsplash.com/photo-1506521781263-d8422e82f27a?w=800"
 };
 try{
  const old=JSON.parse(localStorage.getItem("parkshare_listings")||"[]");
  old.push(item);
  localStorage.setItem("parkshare_listings",JSON.stringify(old));
  closeModal("addModal");this.reset();renderListings();
  showMessage("Your demo listing has been added successfully!");
 }catch(err){showMessage("Could not save listing in this browser.")}
});
document.getElementById("bookingForm").addEventListener("submit",function(e){
 e.preventDefault();
 const f=new FormData(this);
 const phone=f.get("phone").trim();
 if(!/^\+?92[\s-]?3\d{2}[\s-]?\d{7}$/.test(phone)){
  showMessage("Please enter a valid Pakistan mobile number.");
  return;
 }
 const booking={
  id:Date.now(),parkingId:f.get("parkingId"),name:f.get("name"),
  phone:phone,date:f.get("date"),duration:f.get("duration"),
  registration:f.get("registration"),status:"Request received"
 };
 try{
  const old=JSON.parse(localStorage.getItem("parkshare_bookings")||"[]");
  old.push(booking);
  localStorage.setItem("parkshare_bookings",JSON.stringify(old));
  closeModal("bookingModal");this.reset();
  showMessage("Booking request saved in this browser demo!");
 }catch(err){showMessage("Could not save booking.")}
});
document.querySelectorAll(".modal").forEach(m=>{
 m.addEventListener("click",e=>{if(e.target===m)m.classList.remove("show")});
});
renderListings();
</script>
</body>
</html>

