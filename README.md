<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
  <title>Sugar Crown | 3D Bakery & Sweets Experience</title>
  <!-- Google Fonts -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,300;14..32,400;14..32,600;14..32,700;14..32,800&family=Playfair+Display:ital,wght@0,400;0,600;1,400&display=swap" rel="stylesheet">
  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
  <style>
    body {
      margin: 0;
      overflow-x: hidden;
      font-family: 'Inter', sans-serif;
      background-color: #0a0c10;
      color: #f0f0f0;
    }

    /* Canvas 3D Background */
    #canvas-container {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      z-index: 0;
      pointer-events: none;
    }

    /* Main content overlay with glassmorphism */
    .content {
      position: relative;
      z-index: 10;
      max-width: 1400px;
      margin: 0 auto;
      padding: 2rem;
      backdrop-filter: blur(2px);
    }

    /* Header Section with 3D floating card */
    .hero {
      text-align: center;
      padding: 3rem 1rem 5rem;
      perspective: 1200px;
    }

    .hero h1 {
      font-family: 'Playfair Display', serif;
      font-size: 5rem;
      font-weight: 700;
      background: linear-gradient(135deg, #FFD966, #E6B800, #FFB347);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
      text-shadow: 0 0 30px rgba(255, 200, 50, 0.3);
      margin-bottom: 0.5rem;
      animation: fadeInUp 1s ease-out;
    }

    .hero .tagline {
      font-size: 1.3rem;
      letter-spacing: 1px;
      color: #ffd966;
      margin-bottom: 1rem;
      animation: fadeInUp 1s ease-out 0.2s backwards;
    }

    .rating-badge {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      background: rgba(0,0,0,0.5);
      backdrop-filter: blur(8px);
      padding: 0.5rem 1.2rem;
      border-radius: 60px;
      border: 1px solid rgba(255,215,0,0.4);
      animation: fadeInUp 1s ease-out 0.4s backwards;
    }

    .stars {
      color: #FFD700;
      font-size: 1.2rem;
    }

    /* 3D Card Grid */
    .grid-3d {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
      gap: 2rem;
      margin: 4rem 0;
    }

    .card-3d {
      background: rgba(20, 22, 27, 0.75);
      backdrop-filter: blur(12px);
      border-radius: 32px;
      border: 1px solid rgba(255, 215, 0, 0.25);
      padding: 1.5rem;
      transition: all 0.4s cubic-bezier(0.2, 0.9, 0.4, 1.1);
      transform-style: preserve-3d;
      transform: translateZ(0);
      box-shadow: 0 20px 35px -15px rgba(0,0,0,0.5);
    }

    .card-3d:hover {
      transform: translateY(-8px) scale(1.02);
      border-color: rgba(255, 200, 100, 0.8);
      box-shadow: 0 30px 40px -12px rgba(0,0,0,0.6), 0 0 0 1px rgba(255,215,0,0.3);
      background: rgba(30, 32, 40, 0.85);
    }

    .card-icon {
      font-size: 2.5rem;
      color: #ffcc66;
      margin-bottom: 1rem;
    }

    .card-3d h3 {
      font-size: 1.8rem;
      font-weight: 600;
      margin-bottom: 1rem;
      background: linear-gradient(120deg, #fff, #ffd966);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
    }

    .info-row {
      display: flex;
      align-items: center;
      gap: 12px;
      margin: 12px 0;
      font-size: 1rem;
      color: #ddd;
    }

    .info-row i {
      width: 24px;
      color: #ffcc66;
    }

    .badge-open {
      background: #2e7d32;
      padding: 4px 12px;
      border-radius: 40px;
      font-size: 0.8rem;
      font-weight: bold;
      display: inline-block;
    }

    .btn-3d {
      display: inline-block;
      background: linear-gradient(95deg, #ffb347, #ffcc66);
      border: none;
      padding: 12px 24px;
      border-radius: 40px;
      font-weight: bold;
      color: #1e1e1e;
      margin-top: 1rem;
      transition: 0.2s;
      cursor: pointer;
      text-decoration: none;
      box-shadow: 0 4px 12px rgba(0,0,0,0.3);
    }

    .btn-3d:hover {
      transform: scale(1.03);
      background: linear-gradient(95deg, #ffa31a, #ffdd88);
      box-shadow: 0 8px 20px rgba(0,0,0,0.4);
    }

    /* Menu and reviews sections */
    .menu-gallery {
      display: flex;
      flex-wrap: wrap;
      gap: 1rem;
      margin: 1rem 0;
    }

    .menu-item {
      background: rgba(0,0,0,0.5);
      border-radius: 24px;
      padding: 0.5rem 1rem;
      font-size: 0.9rem;
      border-left: 3px solid #ffcc66;
    }

    .review-slider {
      display: flex;
      gap: 1rem;
      overflow-x: auto;
      padding: 1rem 0;
      scrollbar-width: thin;
    }

    .review-card {
      min-width: 260px;
      background: rgba(0,0,0,0.4);
      border-radius: 20px;
      padding: 1rem;
      backdrop-filter: blur(4px);
    }

    /* Map placeholder */
    .map-3d {
      background: #1e1e2a;
      border-radius: 28px;
      padding: 1rem;
      margin: 2rem 0;
      border: 1px solid #ffcc6633;
    }

    footer {
      text-align: center;
      padding: 2rem;
      font-size: 0.8rem;
      opacity: 0.7;
    }

    @keyframes fadeInUp {
      from {
        opacity: 0;
        transform: translateY(30px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    /* Responsive */
    @media (max-width: 768px) {
      .hero h1 { font-size: 3rem; }
      .grid-3d { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>

<div id="canvas-container"></div>

<div class="content">
  <div class="hero">
    <h1>🍰 SUGAR CROWN</h1>
    <div class="tagline">Korba's Finest Sweets & Bakery</div>
    <div class="rating-badge">
      <span class="stars">★★★★★</span>
      <span><strong>4.7</strong> (289 reviews)</span>
      <span>⭐ Indian Sweet Shop</span>
    </div>
  </div>

  <!-- 3D Info Grid -->
  <div class="grid-3d">
    <div class="card-3d">
      <div class="card-icon"><i class="fas fa-map-marker-alt"></i></div>
      <h3>Location</h3>
      <div class="info-row"><i class="fas fa-location-dot"></i> TP Nagar Rd, Indira Commercial Complex, Korba, Transport Nagar, Chhattisgarh 495677</div>
      <div class="info-row"><i class="fas fa-clock"></i> <span class="badge-open">Open now</span> · Closes at 11 PM</div>
      <div class="info-row"><i class="fas fa-phone-alt"></i> 077488 16657</div>
      <a href="#" class="btn-3d" style="margin-top: 1rem;"><i class="fas fa-directions"></i> Get Directions</a>
    </div>

    <div class="card-3d">
      <div class="card-icon"><i class="fas fa-utensils"></i></div>
      <h3>Order Online</h3>
      <div class="info-row"><i class="fab fa-zomato"></i> Order via Zomato</div>
      <div class="info-row"><i class="fas fa-globe"></i> Website: sugarcrown.in</div>
      <div class="info-row"><i class="fas fa-truck"></i> Delivery · Takeaway · Dine-in</div>
      <a href="#" class="btn-3d"><i class="fas fa-shopping-cart"></i> Order Now</a>
    </div>

    <div class="card-3d">
      <div class="card-icon"><i class="fas fa-crown"></i></div>
      <h3>Signature Delights</h3>
      <div class="menu-gallery">
        <span class="menu-item">🍍 Pineapple Cake</span>
        <span class="menu-item">🍫 Black Forest</span>
        <span class="menu-item">🍰 Red Velvet</span>
        <span class="menu-item">🥜 Kaju Katli Cake</span>
        <span class="menu-item">🍪 Choco Chips Pastry</span>
        <span class="menu-item">🍬 Gulab Jamun</span>
      </div>
      <div class="info-row"><i class="fas fa-star-of-life"></i> Also savories & namkeen</div>
      <a href="#" class="btn-3d"><i class="fas fa-receipt"></i> Full Menu</a>
    </div>
  </div>

  <!-- Action Buttons Row -->
  <div style="display: flex; flex-wrap: wrap; gap: 1rem; justify-content: center; margin: 2rem 0;">
    <div class="card-3d" style="flex:1; text-align: center; padding: 1rem;">
      <i class="fas fa-share-alt" style="font-size: 2rem; color:#ffcc66;"></i>
      <h4 style="margin:0.5rem 0">Share</h4>
    </div>
    <div class="card-3d" style="flex:1; text-align: center; padding: 1rem;">
      <i class="fas fa-bookmark" style="font-size: 2rem; color:#ffcc66;"></i>
      <h4 style="margin:0.5rem 0">Save</h4>
    </div>
    <div class="card-3d" style="flex:1; text-align: center; padding: 1rem;">
      <i class="fas fa-comment-dots" style="font-size: 2rem; color:#ffcc66;"></i>
      <h4 style="margin:0.5rem 0">Write a review</h4>
    </div>
  </div>

  <!-- Busy Times / Analytics 3D card -->
  <div class="card-3d" style="margin: 1rem 0;">
    <div style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap;">
      <h3><i class="fas fa-chart-line"></i> Busy Times</h3>
      <span>People usually spend 15 min - 1.5 hours</span>
    </div>
    <div style="display: flex; gap: 0.5rem; margin-top: 1rem; flex-wrap: wrap;">
      <span class="menu-item">Mon</span><span class="menu-item">Tue</span><span class="menu-item">Wed</span><span class="menu-item">Thu</span>
      <span class="menu-item">Fri</span><span class="menu-item">Sat</span><span class="menu-item" style="background:#ffcc6644;">Sun</span>
    </div>
    <div style="background: #2a2a33; border-radius: 20px; padding: 1rem; margin-top: 1rem;">
      <div style="display: flex; justify-content: space-between;"><span>7 PM</span><span>🔥 Peak hour · Usually busy</span></div>
      <div style="height: 6px; background: #ffcc66; width: 85%; border-radius: 4px; margin: 0.5rem 0;"></div>
      <div style="font-size:0.8rem; color:#ccc;">Based on live trends</div>
    </div>
  </div>

  <!-- What people also search for -->
  <div class="card-3d">
    <h3><i class="fas fa-search"></i> Also searched nearby</h3>
    <div style="display: flex; flex-wrap: wrap; gap: 12px; margin: 1rem 0;">
      <span class="menu-item">🍰 Sugar Crown Niharika</span>
      <span class="menu-item">🍪 Natural Sweets N Bakes</span>
      <span class="menu-item">🧁 Raghu Bakery And Sweets</span>
      <span class="menu-item">🎂 Sugar Flexxii</span>
    </div>
  </div>

  <!-- 3D Reviews Summary -->
  <div class="card-3d">
    <h3><i class="fas fa-star-half-alt"></i> What people say</h3>
    <div class="review-slider">
      <div class="review-card">★★★★★ “Best cakes in Korba! Fresh and delicious.”</div>
      <div class="review-card">★★★★☆ “Amazing sweets, must try Kaju Katli.”</div>
      <div class="review-card">★★★★★ “Great ambiance and friendly staff.”</div>
      <div class="review-card">★★★★☆ “Ordered online, quick delivery.”</div>
    </div>
    <div class="info-row"><i class="fas fa-thumbs-up"></i> 4.7 average · 289 total reviews</div>
  </div>

  <!-- Map embed like 3D interactive -->
  <div class="map-3d">
    <div style="display: flex; gap: 12px; align-items: center;">
      <i class="fas fa-map" style="font-size: 2rem; color:#ffcc66;"></i>
      <div><strong>📍 TP Nagar Road, Korba</strong><br>Transport Nagar, Chhattisgarh 495677</div>
    </div>
    <div style="background: #111217; height: 200px; border-radius: 20px; margin-top: 1rem; display: flex; align-items: center; justify-content: center; background-image: radial-gradient(circle at 30% 40%, #ffcc6622 2%, transparent 2.5%); background-size: 28px 28px;">
      <i class="fas fa-location-dot" style="font-size: 3rem; color: #ffcc66; text-shadow: 0 0 12px rgba(0,0,0,0.8);"></i>
      <span style="margin-left: 8px; background: #000000aa; padding: 4px 12px; border-radius: 30px;">Interactive 3D Map View</span>
    </div>
  </div>

  <footer>
    <i class="fas fa-crown"></i> Sugar Crown — Taste the Royalty | Data based on Google Search & reviews
  </footer>
</div>

<!-- Three.js and 3D Animation -->
<script type="importmap">
  {
    "imports": {
      "three": "https://unpkg.com/three@0.128.0/build/three.module.js"
    }
  }
</script>

<script type="module">
  import * as THREE from 'three';

  const container = document.getElementById('canvas-container');
  const scene = new THREE.Scene();
  scene.background = new THREE.Color(0x05070a);
  scene.fog = new THREE.FogExp2(0x05070a, 0.008);

  const camera = new THREE.PerspectiveCamera(45, window.innerWidth / window.innerHeight, 0.1, 1000);
  camera.position.set(0, 2, 12);
  camera.lookAt(0, 0, 0);

  const renderer = new THREE.WebGLRenderer({ antialias: true, alpha: false });
  renderer.setSize(window.innerWidth, window.innerHeight);
  renderer.setPixelRatio(window.devicePixelRatio);
  container.appendChild(renderer.domElement);

  // Lights
  const ambientLight = new THREE.AmbientLight(0x222222);
  scene.add(ambientLight);
  const mainLight = new THREE.DirectionalLight(0xffeedd, 1);
  mainLight.position.set(5, 10, 7);
  scene.add(mainLight);
  const backLight = new THREE.PointLight(0xffaa66, 0.5);
  backLight.position.set(-2, 1, -5);
  scene.add(backLight);
  const fillLight = new THREE.PointLight(0x88aaff, 0.3);
  fillLight.position.set(3, 1, 4);
  scene.add(fillLight);

  // Floating particles / stars
  const starGeometry = new THREE.BufferGeometry();
  const starCount = 1200;
  const starPositions = new Float32Array(starCount * 3);
  for (let i = 0; i < starCount; i++) {
    starPositions[i*3] = (Math.random() - 0.5) * 200;
    starPositions[i*3+1] = (Math.random() - 0.5) * 100;
    starPositions[i*3+2] = (Math.random() - 0.5) * 80 - 30;
  }
  starGeometry.setAttribute('position', new THREE.BufferAttribute(starPositions, 3));
  const starMaterial = new THREE.PointsMaterial({ color: 0xffdd99, size: 0.12, transparent: true, opacity: 0.7 });
  const stars = new THREE.Points(starGeometry, starMaterial);
  scene.add(stars);

  // Main 3D objects: Rotating Golden Crown Torus + floating sweets
  const crownGroup = new THREE.Group();
  
  // Golden torus knot (elegant crown representation)
  const knotGeo = new THREE.TorusKnotGeometry(1.2, 0.22, 180, 24, 3, 4);
  const goldMat = new THREE.MeshStandardMaterial({ color: 0xffaa44, emissive: 0x442200, roughness: 0.3, metalness: 0.85 });
  const knot = new THREE.Mesh(knotGeo, goldMat);
  crownGroup.add(knot);
  
  // surrounding floating spheres (cake pops / sweets)
  const sphereMat = new THREE.MeshStandardMaterial({ color: 0xffaa66, emissive: 0x552200, roughness: 0.2 });
  for (let i = 0; i < 12; i++) {
    const sphere = new THREE.Mesh(new THREE.SphereGeometry(0.18, 24, 16), sphereMat);
    const angle = (i / 12) * Math.PI * 2;
    const radius = 1.6;
    sphere.position.set(Math.cos(angle) * radius, Math.sin(angle) * radius * 0.7, Math.sin(angle) * 0.5);
    crownGroup.add(sphere);
  }
  
  // smaller sparkles
  const sparkleMat = new THREE.MeshStandardMaterial({ color: 0xffcc88, emissive: 0xff8844 });
  for (let i = 0; i < 40; i++) {
    const spark = new THREE.Mesh(new THREE.SphereGeometry(0.06, 8, 8), sparkleMat);
    spark.position.set((Math.random() - 0.5) * 2.4, (Math.random() - 0.5) * 1.8, (Math.random() - 0.5) * 1.2);
    crownGroup.add(spark);
  }
  
  scene.add(crownGroup);
  crownGroup.position.y = 0.5;

  // Floating desserts around scene (mini cupcakes)
  const dessertGroup = new THREE.Group();
  const cupcakeMat = new THREE.MeshStandardMaterial({ color: 0xffaa88 });
  for (let i = 0; i < 30; i++) {
    const cake = new THREE.Mesh(new THREE.CylinderGeometry(0.12, 0.16, 0.2, 8), cupcakeMat);
    cake.position.x = (Math.random() - 0.5) * 12;
    cake.position.y = (Math.random() - 0.5) * 4 + 1;
    cake.position.z = (Math.random() - 0.5) * 8 - 3;
    cake.scale.setScalar(0.7 + Math.random() * 0.8);
    dessertGroup.add(cake);
  }
  scene.add(dessertGroup);

  // Rotating ring
  const ringGeo = new THREE.TorusGeometry(1.9, 0.05, 64, 200);
  const ringMat = new THREE.MeshStandardMaterial({ color: 0xffaa55, emissive: 0x442200 });
  const ring = new THREE.Mesh(ringGeo, ringMat);
  scene.add(ring);
  ring.position.y = 0.3;

  // Floating particles around camera (dust)
  const particleCount = 800;
  const particleGeo = new THREE.BufferGeometry();
  const particlePositions = new Float32Array(particleCount * 3);
  for (let i = 0; i < particleCount; i++) {
    particlePositions[i*3] = (Math.random() - 0.5) * 25;
    particlePositions[i*3+1] = (Math.random() - 0.5) * 12;
    particlePositions[i*3+2] = (Math.random() - 0.5) * 15 - 5;
  }
  particleGeo.setAttribute('position', new THREE.BufferAttribute(particlePositions, 3));
  const particleMat = new THREE.PointsMaterial({ color: 0xffcc77, size: 0.05, transparent: true });
  const particles = new THREE.Points(particleGeo, particleMat);
  scene.add(particles);

  // Animation variables
  let time = 0;
  function animate() {
    requestAnimationFrame(animate);
    time += 0.012;
    
    // Rotate crown knot
    knot.rotation.x = Math.sin(time * 0.5) * 0.2;
    knot.rotation.y = time * 0.6;
    knot.rotation.z = Math.sin(time * 0.3) * 0.1;
    
    crownGroup.rotation.y = time * 0.2;
    crownGroup.rotation.x = Math.sin(time * 0.2) * 0.1;
    
    ring.rotation.x = time * 0.3;
    ring.rotation.z = time * 0.2;
    
    // floating desserts gentle movement
    dessertGroup.children.forEach((child, idx) => {
      child.position.y += Math.sin(time * 0.8 + idx) * 0.003;
      child.rotation.y += 0.02;
    });
    
    stars.rotation.y += 0.0005;
    stars.rotation.x += 0.0003;
    particles.rotation.y += 0.0002;
    
    // subtle camera movement
    camera.position.x += (0 - camera.position.x) * 0.02;
    camera.lookAt(0, 0.5, 0);
    
    renderer.render(scene, camera);
  }
  
  animate();

  // resize handler
  window.addEventListener('resize', onWindowResize, false);
  function onWindowResize() {
    camera.aspect = window.innerWidth / window.innerHeight;
    camera.updateProjectionMatrix();
    renderer.setSize(window.innerWidth, window.innerHeight);
  }
  
  // simple mousemove parallax for 3D objects (light effect)
  document.addEventListener('mousemove', (event) => {
    const mouseX = (event.clientX / window.innerWidth) * 2 - 1;
    const mouseY = (event.clientY / window.innerHeight) * 2 - 1;
    crownGroup.rotation.y += (mouseX * 0.5 - crownGroup.rotation.y) * 0.05;
    crownGroup.rotation.x += (mouseY * 0.3 - crownGroup.rotation.x) * 0.05;
  });
</script>
</body>
</html>
