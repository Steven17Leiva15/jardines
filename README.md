# Educación ambiental
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Biodiversidad Global</title>
    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0-alpha1/dist/css/bootstrap.min.css" rel="stylesheet">
    <!-- Font Awesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        .bio-icon {
            font-size: 2.5rem;
            margin-bottom: 1rem;
            color: #28a745;
        }
        .card-hover:hover {
            transform: translateY(-5px);
            transition: all 0.3s ease;
            box-shadow: 0 10px 20px rgba(0,0,0,0.1);
        }
        .hero-section {
            background: linear-gradient(135deg, #2c8a4f, #4cb56a);
            color: white;
            padding: 5rem 0;
            margin-bottom: 3rem;
        }
        .stat-card {
            border-left: 5px solid #28a745;
        }
        .hotspot-card {
            border-top: 5px solid #dc3545;
        }
        .threat-card {
            border-top: 5px solid #ffc107;
        }
    </style>
</head>
<body>
    <!-- Navbar -->
    <nav class="navbar navbar-expand-lg navbar-dark bg-success">
        <div class="container">
            <a class="navbar-brand" href="#">
                <i class="fas fa-leaf me-2"></i>Biodiversidad Global
            </a>
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="navbarNav">
                <ul class="navbar-nav ms-auto">
                    <li class="nav-item">
                        <a class="nav-link" href="#importancia">Importancia</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#tipos">Tipos</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#hotspots">Hotspots</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#amenazas">Amenazas</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#conservacion">Conservación</a>
                    </li>
                </ul>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="hero-section text-center">
        <div class="container">
            <h1 class="display-4 fw-bold mb-4">La Riqueza de la Biodiversidad</h1>
            <p class="lead mb-5">Explora la increíble variedad de vida en nuestro planeta y su importancia para el futuro de la humanidad</p>
            <a href="#importancia" class="btn btn-light btn-lg px-4 me-2">Descubrir</a>
            <a href="#conservacion" class="btn btn-outline-light btn-lg px-4">Cómo Ayudar</a>
        </div>
    </section>

    <!-- Importancia de la Biodiversidad -->
    <section id="importancia" class="py-5">
        <div class="container">
            <h2 class="text-center mb-5">¿Por qué es importante la Biodiversidad?</h2>
            <div class="row g-4">
                <!-- Card 1 -->
                <div class="col-md-4">
                    <div class="card h-100 card-hover">
                        <div class="card-body text-center">
                            <i class="fas fa-seedling bio-icon"></i>
                            <h4 class="card-title">Soporte Vital</h4>
                            <p class="card-text">La biodiversidad provee los sistemas esenciales que sostienen la vida en la Tierra, incluyendo producción de oxígeno, purificación del agua y formación de suelos fértiles.</p>
                        </div>
                    </div>
                </div>
                
                <!-- Card 2 -->
                <div class="col-md-4">
                    <div class="card h-100 card-hover">
                        <div class="card-body text-center">
                            <i class="fas fa-pills bio-icon"></i>
                            <h4 class="card-title">Salud Humana</h4>
                            <p class="card-text">Más del 50% de los medicamentos modernos provienen de fuentes naturales. La biodiversidad es clave para avances médicos y resistencia a enfermedades.</p>
                        </div>
                    </div>
                </div>
                
                <!-- Card 3 -->
                <div class="col-md-4">
                    <div class="card h-100 card-hover">
                        <div class="card-body text-center">
                            <i class="fas fa-dollar-sign bio-icon"></i>
                            <h4 class="card-title">Economía Global</h4>
                            <p class="card-text">Los servicios ecosistémicos valen aproximadamente $125 billones anuales. Sectores como agricultura, turismo y pesca dependen directamente de la biodiversidad.</p>
                        </div>
                    </div>
                </div>
                
                <!-- Card 4 -->
                <div class="col-md-6">
                    <div class="card h-100 card-hover">
                        <div class="card-body text-center">
                            <i class="fas fa-shield-alt bio-icon"></i>
                            <h4 class="card-title">Resiliencia Climática</h4>
                            <p class="card-text">Ecosistemas diversos son más resistentes al cambio climático. Los bosques absorben el 30% de las emisiones anuales de CO₂.</p>
                        </div>
                    </div>
                </div>
                
                <!-- Card 5 -->
                <div class="col-md-6">
                    <div class="card h-100 card-hover">
                        <div class="card-body text-center">
                            <i class="fas fa-culture bio-icon"></i>
                            <h4 class="card-title">Valor Cultural</h4>
                            <p class="card-text">La biodiversidad está intrínsecamente ligada a identidades culturales, tradiciones y conocimientos ancestrales de comunidades en todo el mundo.</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Tipos de Biodiversidad -->
    <section id="tipos" class="py-5 bg-light">
        <div class="container">
            <h2 class="text-center mb-5">Tipos de Biodiversidad</h2>
            <div class="row">
                <div class="col-lg-4 mb-4">
                    <div class="card h-100">
                        <img src="https://www.larendija.es/wp-content/uploads/2020/06/Biodiversidad-cartel-1-1.jpg" class="card-img-top" alt="Diversidad genética">
                        <div class="card-body">
                            <h4 class="card-title">Diversidad Genética</h4>
                            <p class="card-text">Variación de genes dentro de una misma especie. Esencial para la adaptación y supervivencia frente a cambios ambientales.</p>
                            <ul class="list-group list-group-flush">
                                <li class="list-group-item"><i class="fas fa-dna text-primary me-2"></i> Base de la evolución</li>
                                <li class="list-group-item"><i class="fas fa-wheat text-warning me-2"></i> Crucial para cultivos</li>
                                <li class="list-group-item"><i class="fas fa-virus text-danger me-2"></i> Resistencia a enfermedades</li>
                            </ul>
                        </div>
                    </div>
                </div>
                <div class="col-lg-4 mb-4">
                    <div class="card h-100">
                        <img src="https://www.revistaeyn.com/binrepository/1451x900/126c0/1200d900/none/26086/WDMM/captura-de-pantalla-2022-07-18-a-la-s_2007253_20220718105539.jpg" class="card-img-top" alt="Diversidad de especies">
                        <div class="card-body">
                            <h4 class="card-title">Diversidad de Especies</h4>
                            <p class="card-text">Variedad de especies en una región. Se estima que existen 8.7 millones de especies en la Tierra (solo conocemos 1.2 millones).</p>
                            <ul class="list-group list-group-flush">
                                <li class="list-group-item"><i class="fas fa-frog text-success me-2"></i> 1 millón de especies animales</li>
                                <li class="list-group-item"><i class="fas fa-tree text-success me-2"></i> 300,000 especies vegetales</li>
                                <li class="list-group-item"><i class="fas fa-bug text-success me-2"></i> 5.5 millones de insectos</li>
                            </ul>
                        </div>
                    </div>
                </div>
                <div class="col-lg-4 mb-4">
                    <div class="card h-100">
                        <img src="https://i.pinimg.com/564x/39/8a/62/398a62841a7698e257b31f6ee39796ef.jpg" class="card-img-top" alt="Diversidad de ecosistemas">
                        <div class="card-body">
                            <h4 class="card-title">Diversidad de Ecosistemas</h4>
                            <p class="card-text">Variedad de hábitats, comunidades ecológicas y procesos ecológicos. Incluye bosques, desiertos, humedales, arrecifes, etc.</p>
                            <ul class="list-group list-group-flush">
                                <li class="list-group-item"><i class="fas fa-water text-info me-2"></i> 70% de la superficie terrestre</li>
                                <li class="list-group-item"><i class="fas fa-mountain text-secondary me-2"></i> 14 biomas principales</li>
                                <li class="list-group-item"><i class="fas fa-globe-americas text-primary me-2"></i> 500 ecorregiones</li>
                            </ul>
                        </div>
                    </div>
                </div>
            </div>
            
            <div class="row mt-4">
                <div class="col-12">
                    <div class="card">
                        <div class="card-body">
                            <h4 class="card-title">Niveles de Biodiversidad</h4>
                            <div class="table-responsive">
                                <table class="table table-striped">
                                    <thead class="table-success">
                                        <tr>
                                            <th>Nivel</th>
                                            <th>Descripción</th>
                                            <th>Ejemplo</th>
                                            <th>Importancia</th>
                                        </tr>
                                    </thead>
                                    <tbody>
                                        <tr>
                                            <td>Genética</td>
                                            <td>Variación dentro de especies</td>
                                            <td>Razas de maíz</td>
                                            <td>Adaptación, resistencia</td>
                                        </tr>
                                        <tr>
                                            <td>Específica</td>
                                            <td>Variedad entre especies</td>
                                            <td>Mamíferos en un bosque</td>
                                            <td>Funcionamiento ecosistémico</td>
                                        </tr>
                                        <tr>
                                            <td>Ecosistémica</td>
                                            <td>Variedad de hábitats</td>
                                            <td>Bosques vs humedales</td>
                                            <td>Servicios ecosistémicos</td>
                                        </tr>
                                        <tr>
                                            <td>Funcional</td>
                                            <td>Diversidad de roles ecológicos</td>
                                            <td>Polinizadores vs depredadores</td>
                                            <td>Estabilidad ecológica</td>
                                        </tr>
                                    </tbody>
                                </table>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Hotspots de Biodiversidad -->
    <section id="hotspots" class="py-5">
        <div class="container">
            <h2 class="text-center mb-5">Hotspots de Biodiversidad</h2>
            <div class="row g-4">
                <div class="col-md-6 col-lg-3">
                    <div class="card h-100 hotspot-card">
                        <img src="https://static.nuso.org/media/cache/e9/50/e9505c50dacb7ee89139d5d3fbe42c5c.jpg" class="card-img-top" alt="Amazonía">
                        <div class="card-body">
                            <h5 class="card-title">Amazonía</h5>
                            <p class="card-text">El bosque tropical más grande del mundo alberga el 10% de todas las especies conocidas.</p>
                            <ul class="list-unstyled small">
                                <li><i class="fas fa-tree text-success me-2"></i> 40,000 especies de plantas</li>
                                <li><i class="fas fa-frog text-success me-2"></i> 2.5 millones de especies de insectos</li>
                                <li><i class="fas fa-exclamation-triangle text-danger me-2"></i> 17% deforestado</li>
                            </ul>
                        </div>
                    </div>
                </div>
                <div class="col-md-6 col-lg-3">
                    <div class="card h-100 hotspot-card">
                        <img src="https://www.nationalgeographic.com.es/medio/2014/07/31/13008_1000x674.jpg" class="card-img-top" alt="Madagascar">
                        <div class="card-body">
                            <h5 class="card-title">Madagascar</h5>
                            <p class="card-text">El 90% de sus especies son endémicas, incluyendo todos los lémures.</p>
                            <ul class="list-unstyled small">
                                <li><i class="fas fa-tree text-success me-2"></i> 12,000 especies de plantas</li>
                                <li><i class="fas fa-frog text-success me-2"></i> 100% de lémures únicos</li>
                                <li><i class="fas fa-exclamation-triangle text-danger me-2"></i> 90% de bosque original perdido</li>
                            </ul>
                        </div>
                    </div>
                </div>
                <div class="col-md-6 col-lg-3">
                    <div class="card h-100 hotspot-card">
                        <img src="https://st952has20018.wordpress.com/wp-content/uploads/2018/04/125712.jpg?w=685" class="card-img-top" alt="Indo-Birmania">
                        <div class="card-body">
                            <h5 class="card-title">Indo-Birmania</h5>
                            <p class="card-text">Incluye el Mekong, con descubrimientos de nuevas especies cada año.</p>
                            <ul class="list-unstyled small">
                                <li><i class="fas fa-tree text-success me-2"></i> 13,500 especies de plantas</li>
                                <li><i class="fas fa-fish text-success me-2"></i> 1,200 especies de peces</li>
                                <li><i class="fas fa-exclamation-triangle text-danger me-2"></i> 95% de hábitat original perdido</li>
                            </ul>
                        </div>
                    </div>
                </div>
                <div class="col-md-6 col-lg-3">
                    <div class="card h-100 hotspot-card">
                        <img src="https://www.worldatlas.com/r/w1200/upload/4d/54/9c/shutterstock-1037535631-min.jpg" class="card-img-top" alt="Sundaland">
                        <div class="card-body">
                            <h5 class="card-title">Sundaland</h5>
                            <p class="card-text">Incluye Borneo y Sumatra, con especies icónicas como orangutanes y tigres.</p>
                            <ul class="list-unstyled small">
                                <li><i class="fas fa-tree text-success me-2"></i> 25,000 especies de plantas</li>
                                <li><i class="fas fa-otter text-success me-2"></i> 380 especies de mamíferos</li>
                                <li><i class="fas fa-exclamation-triangle text-danger me-2"></i> 94% de bosque original perdido</li>
                            </ul>
                        </div>
                    </div>
                </div>
            </div>
            
            <div class="row mt-5">
                <div class="col-md-6">
                    <div class="card">
                        <div class="card-body">
                            <h4 class="card-title">Criterios para Hotspots</h4>
                            <div class="alert alert-success">
                                <i class="fas fa-info-circle me-2"></i> Un hotspot debe contener al menos 1,500 especies de plantas endémicas y haber perdido más del 70% de su vegetación original.
                            </div>
                            <ul class="list-group">
                                <li class="list-group-item d-flex justify-content-between align-items-center">
                                    Total de hotspots
                                    <span class="badge bg-success rounded-pill">36</span>
                                </li>
                                <li class="list-group-item d-flex justify-content-between align-items-center">
                                    Porcentaje de superficie terrestre
                                    <span class="badge bg-success rounded-pill">2.4%</span>
                                </li>
                                <li class="list-group-item d-flex justify-content-between align-items-center">
                                    Especies de plantas endémicas
                                    <span class="badge bg-success rounded-pill">50%</span>
                                </li>
                                <li class="list-group-item d-flex justify-content-between align-items-center">
                                    Especies de vertebrados endémicos
                                    <span class="badge bg-success rounded-pill">42%</span>
                                </li>
                            </ul>
                        </div>
                    </div>
                </div>
                <div class="col-md-6">
                    <div class="card">
                        <div class="card-body">
                            <h4 class="card-title">Distribución Global</h4>
                            <div class="progress mb-3" style="height: 30px;">
                                <div class="progress-bar bg-success" role="progressbar" style="width: 35%;" aria-valuenow="35" aria-valuemin="0" aria-valuemax="100">
                                    América 35%
                                </div>
                            </div>
                            <div class="progress mb-3" style="height: 30px;">
                                <div class="progress-bar bg-info" role="progressbar" style="width: 28%;" aria-valuenow="28" aria-valuemin="0" aria-valuemax="100">
                                    Asia 28%
                                </div>
                            </div>
                            <div class="progress mb-3" style="height: 30px;">
                                <div class="progress-bar bg-warning" role="progressbar" style="width: 22%;" aria-valuenow="22" aria-valuemin="0" aria-valuemax="100">
                                    África 22%
                                </div>
                            </div>
                            <div class="progress mb-3" style="height: 30px;">
                                <div class="progress-bar bg-danger" role="progressbar" style="width: 15%;" aria-valuenow="15" aria-valuemin="0" aria-valuemax="100">
                                    Oceanía 15%
                                </div>
                            </div>
                            <div class="alert alert-warning mt-3">
                                <i class="fas fa-exclamation-triangle me-2"></i> Estos ecosistemas albergan más de la mitad de las especies vegetales y animales del mundo en solo el 2.4% de la superficie terrestre.
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Amenazas a la Biodiversidad -->
    <section id="amenazas" class="py-5 bg-light">
        <div class="container">
            <h2 class="text-center mb-5">Amenazas a la Biodiversidad</h2>
            <div class="row g-4">
                <div class="col-md-6 col-lg-4">
                    <div class="card h-100 threat-card">
                        <div class="card-body">
                            <div class="d-flex align-items-center mb-3">
                                <i class="fas fa-tree text-danger me-3" style="font-size: 2rem;"></i>
                                <h5 class="card-title mb-0">Deforestación</h5>
                            </div>
                            <p class="card-text">Se pierden 10 millones de hectáreas de bosque anuales (tamaño de Islandia). Principal causa de extinción de especies.</p>
                            <div class="progress mb-2">
                                <div class="progress-bar bg-danger" role="progressbar" style="width: 80%;" aria-valuenow="80" aria-valuemin="0" aria-valuemax="100">80% causas antropogénicas</div>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="col-md-6 col-lg-4">
                    <div class="card h-100 threat-card">
                        <div class="card-body">
                            <div class="d-flex align-items-center mb-3">
                                <i class="fas fa-temperature-high text-warning me-3" style="font-size: 2rem;"></i>
                                <h5 class="card-title mb-0">Cambio Climático</h5>
                            </div>
                            <p class="card-text">1°C de aumento global amenaza con extinción al 8% de las especies. Los arrecifes de coral son especialmente vulnerables.</p>
                            <div class="progress mb-2">
                                <div class="progress-bar bg-warning" role="progressbar" style="width: 65%;" aria-valuenow="65" aria-valuemin="0" aria-valuemax="100">65% ecosistemas afectados</div>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="col-md-6 col-lg-4">
                    <div class="card h-100 threat-card">
                        <div class="card-body">
                            <div class="d-flex align-items-center mb-3">
                                <i class="fas fa-paw text-danger me-3" style="font-size: 2rem;"></i>
                                <h5 class="card-title mb-0">Sobreexplotación</h5>
                            </div>
                            <p class="card-text">Caza, pesca y recolección insostenibles afectan a más de 1,300 especies de mamíferos y aves.</p>
                            <div class="progress mb-2">
                                <div class="progress-bar bg-danger" role="progressbar" style="width: 75%;" aria-valuenow="75" aria-valuemin="0" aria-valuemax="100">75% poblaciones disminuidas</div>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="col-md-6 col-lg-4">
                    <div class="card h-100 threat-card">
                        <div class="card-body">
                            <div class="d-flex align-items-center mb-3">
                                <i class="fas fa-virus text-warning me-3" style="font-size: 2rem;"></i>
                                <h5 class="card-title mb-0">Especies Invasoras</h5>
                            </div>
                            <p class="card-text">Responsables del 40% de extinciones desde el siglo XVII. Causan daños por $1.4 billones anuales.</p>
                            <div class="progress mb-2">
                                <div class="progress-bar bg-warning" role="progressbar" style="width: 40%;" aria-valuenow="40" aria-valuemin="0" aria-valuemax="100">40% extinciones recientes</div>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="col-md-6 col-lg-4">
                    <div class="card h-100 threat-card">
                        <div class="card-body">
                            <div class="d-flex align-items-center mb-3">
                                <i class="fas fa-industry text-danger me-3" style="font-size: 2rem;"></i>
                                <h5 class="card-title mb-0">Contaminación</h5>
                            </div>
                            <p class="card-text">8 millones de toneladas de plástico llegan al océano cada año. La contaminación química afecta a todas las especies.</p>
                            <div class="progress mb-2">
                                <div class="progress-bar bg-danger" role="progressbar" style="width: 90%;" aria-valuenow="90" aria-valuemin="0" aria-valuemax="100">90% aves marinas con plástico</div>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="col-md-6 col-lg-4">
                    <div class="card h-100 threat-card">
                        <div class="card-body">
                            <div class="d-flex align-items-center mb-3">
                                <i class="fas fa-city text-warning me-3" style="font-size: 2rem;"></i>
                                <h5 class="card-title mb-0">Urbanización</h5>
                            </div>
                            <p class="card-text">Las ciudades cubren el 3% de la superficie terrestre pero afectan al 40% de áreas naturales circundantes.</p>
                            <div class="progress mb-2">
                                <div class="progress-bar bg-warning" role="progressbar" style="width: 70%;" aria-valuenow="70" aria-valuemin="0" aria-valuemax="100">70% pérdida hábitats</div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
            
            <div class="row mt-5">
                <div class="col-12">
                    <div class="card">
                        <div class="card-body">
                            <h4 class="card-title">Estado Actual de la Biodiversidad</h4>
                            <div class="alert alert-danger">
                                <i class="fas fa-exclamation-triangle me-2"></i> Estamos experimentando la 6ta extinción masiva, con tasas de extinción 100-1,000 veces superiores a lo normal.
                            </div>
                            <div class="row text-center">
                                <div class="col-md-3 mb-3">
                                    <div class="card bg-danger text-white">
                                        <div class="card-body">
                                            <h2 class="display-6">68%</h2>
                                            <p class="small">Poblaciones de vertebrados disminuidas desde 1970</p>
                                        </div>
                                    </div>
                                </div>
                                <div class="col-md-3 mb-3">
                                    <div class="card bg-warning text-dark">
                                        <div class="card-body">
                                            <h2 class="display-6">1M</h2>
                                            <p class="small">Especies amenazadas de extinción</p>
                                        </div>
                                    </div>
                                </div>
                                <div class="col-md-3 mb-3">
                                    <div class="card bg-info text-white">
                                        <div class="card-body">
                                            <h2 class="display-6">75%</h2>
                                            <p class="small">Superficie terrestre alterada por humanos</p>
                                        </div>
                                    </div>
                                </div>
                                <div class="col-md-3 mb-3">
                                    <div class="card bg-success text-white">
                                        <div class="card-body">
                                            <h2 class="display-6">0.1%</h2>
                                            <p class="small">Tasa de extinción natural esperada</p>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Conservación -->
    <section id="conservacion" class="py-5">
        <div class="container">
            <h2 class="text-center mb-5">Conservación de la Biodiversidad</h2>
            <div class="row">
                <div class="col-lg-6 mb-4">
                    <div class="card h-100">
                        <div class="card-body">
                            <h4 class="card-title">Estrategias de Conservación</h4>
                            <div class="accordion" id="accordionConservacion">
                                <div class="accordion-item">
                                    <h2 class="accordion-header">
                                        <button class="accordion-button" type="button" data-bs-toggle="collapse" data-bs-target="#collapseOne">
                                            <i class="fas fa-tree me-2 text-success"></i> Áreas Protegidas
                                        </button>
                                    </h2>
                                    <div id="collapseOne" class="accordion-collapse collapse show" data-bs-parent="#accordionConservacion">
                                        <div class="accordion-body">
                                            Actualmente cubren el 15% de la superficie terrestre y 7% de los océanos. Objetivo 2030: 30% de áreas protegidas. Incluyen parques nacionales, reservas de biosfera y santuarios.
                                        </div>
                                    </div>
                                </div>
                                <div class="accordion-item">
                                    <h2 class="accordion-header">
                                        <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#collapseTwo">
                                            <i class="fas fa-dna me-2 text-primary"></i> Bancos de Genes
                                        </button>
                                    </h2>
                                    <div id="collapseTwo" class="accordion-collapse collapse" data-bs-parent="#accordionConservacion">
                                        <div class="accordion-body">
                                            Almacenan semillas, espermatozoides, óvulos y tejidos de especies en peligro. El Banco Mundial de Semillas en Svalbard conserva más de 1 millón de muestras a -18°C.
                                        </div>
                                    </div>
                                </div>
                                <div class="accordion-item">
                                    <h2 class="accordion-header">
                                        <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#collapseThree">
                                            <i class="fas fa-hands-helping me-2 text-info"></i> Comunidades Locales
                                        </button>
                                    </h2>
                                    <div id="collapseThree" class="accordion-collapse collapse" data-bs-parent="#accordionConservacion">
                                        <div class="accordion-body">
                                            Los pueblos indígenas protegen el 80% de la biodiversidad mundial en solo el 22% de la superficie terrestre. Programas de conservación comunitaria son clave.
                                        </div>
                                    </div>
                                </div>
                                <div class="accordion-item">
                                    <h2 class="accordion-header">
                                        <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#collapseFour">
                                            <i class="fas fa-recycle me-2 text-warning"></i> Restauración Ecológica
                                        </button>
                                    </h2>
                                    <div id="collapseFour" class="accordion-collapse collapse" data-bs-parent="#accordionConservacion">
                                        <div class="accordion-body">
                                            Proyectos como el Desafío de Bonn buscan restaurar 350 millones de hectáreas para 2030. La restauración puede recuperar hasta el 20% de la biodiversidad perdida.
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="col-lg-6 mb-4">
                    <div class="card h-100">
                        <div class="card-body">
                            <h4 class="card-title">¿Cómo Puedes Ayudar?</h4>
                            <ul class="list-group list-group-flush">
                                <li class="list-group-item">
                                    <div class="d-flex align-items-center">
                                        <i class="fas fa-shopping-bag text-success me-3" style="font-size: 1.5rem;"></i>
                                        <div>
                                            <h6 class="mb-1">Consumo Responsable</h6>
                                            <p class="small mb-0">Elige productos sostenibles, reduce carne, evita aceite de palma no certificado.</p>
                                        </div>
                                    </div>
                                </li>
                                <li class="list-group-item">
                                    <div class="d-flex align-items-center">
                                        <i class="fas fa-leaf text-success me-3" style="font-size: 1.5rem;"></i>
                                        <div>
                                            <h6 class="mb-1">Jardines Biodiversos</h6>
                                            <p class="small mb-0">Planta especies nativas, crea hábitats para polinizadores, evita pesticidas.</p>
                                        </div>
                                    </div>
                                </li>
                                <li class="list-group-item">
                                    <div class="d-flex align-items-center">
                                        <i class="fas fa-hand-holding-usd text-success me-3" style="font-size: 1.5rem;"></i>
                                        <div>
                                            <h6 class="mb-1">Apoya Organizaciones</h6>
                                            <p class="small mb-0">WWF, Conservation International, The Nature Conservancy, entre otras.</p>
                                        </div>
                                    </div>
                                </li>
                                <li class="list-group-item">
                                    <div class="d-flex align-items-center">
                                        <i class="fas fa-microphone text-success me-3" style="font-size: 1.5rem;"></i>
                                        <div>
                                            <h6 class="mb-1">Aboga por Políticas</h6>
                                            <p class="small mb-0">Vota por líderes con agendas ambientales, participa en consultas públicas.</p>
                                        </div>
                                    </div>
                                </li>
                                <li class="list-group-item">
                                    <div class="d-flex align-items-center">
                                        <i class="fas fa-graduation-cap text-success me-3" style="font-size: 1.5rem;"></i>
                                        <div>
                                            <h6 class="mb-1">Educa a Otros</h6>
                                            <p class="small mb-0">Comparte información, organiza charlas, participa en ciencia ciudadana.</p>
                                        </div>
                                    </div>
                                </li>
                            </ul>
                        </div>
                    </div>
                </div>
            </div>
            
            <div class="row mt-4">
                <div class="col-12">
                    <div class="card bg-success text-white">
                        <div class="card-body">
                            <div class="row align-items-center">
                                <div class="col-md-8">
                                    <h4 class="card-title">Éxitos en Conservación</h4>
                                    <p class="card-text">A pesar de los desafíos, hay historias de éxito que demuestran que la conservación funciona cuando hay voluntad política y participación comunitaria.</p>
                                    <div class="row">
                                        <div class="col-6">
                                            <ul class="list-unstyled">
                                                <li><i class="fas fa-check me-2"></i> Gorilas de montaña (+25%)</li>
                                                <li><i class="fas fa-check me-2"></i> Tigres en Nepal (+60%)</li>
                                                <li><i class="fas fa-check me-2"></i> Ballenas jorobadas (recuperación)</li>
                                            </ul>
                                        </div>
                                        <div class="col-6">
                                            <ul class="list-unstyled">
                                                <li><i class="fas fa-check me-2"></i> Águila calva (retirada de peligro)</li>
                                                <li><i class="fas fa-check me-2"></i> Panda gigante (vulnerable a estable)</li>
                                                <li><i class="fas fa-check me-2"></i> 100+ especies salvadas de extinción</li>
                                            </ul>
                                        </div>
                                    </div>
                                </div>
                                <div class="col-md-4 text-center">
                                    <img src="https://images.unsplash.com/photo-1534188753412-3e26d0d618d6?ixlib=rb-1.2.1&auto=format&fit=crop&w=300&q=80" alt="Éxitos conservación" class="img-fluid rounded">
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Call to Action -->
    <section class="py-5 text-white" style="background: linear-gradient(135deg, #1e3c72, #2a5298);">
        <div class="container text-center">
            <h2 class="mb-4">Únete a la Conservación de la Biodiversidad</h2>
            <p class="lead mb-5">Suscríbete para recibir información sobre cómo proteger la vida en nuestro planeta y acciones concretas que puedes tomar.</p>
            <form class="row g-3 justify-content-center">
                <div class="col-md-8">
                    <div class="input-group mb-3">
                        <input type="email" class="form-control form-control-lg" placeholder="Tu correo electrónico">
                        <button class="btn btn-success btn-lg" type="submit">Suscribirse</button>
                    </div>
                    <div class="form-check">
                        <input class="form-check-input" type="checkbox" id="privacidad">
                        <label class="form-check-label" for="privacidad">
                            Acepto recibir información sobre conservación
                        </label>
                    </div>
                </div>
            </form>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-dark text-white py-4">
        <div class="container">
            <div class="row">
                <div class="col-md-4 mb-4 mb-md-0">
                    <h5><i class="fas fa-leaf me-2"></i>Biodiversidad Global</h5>
                    <p class="small">Información científica y actualizada sobre la diversidad biológica de nuestro planeta y su conservación.</p>
                    <div class="social-icons">
                        <a href="#" class="text-white me-2"><i class="fab fa-facebook-f"></i></a>
                        <a href="#" class="text-white me-2"><i class="fab fa-twitter"></i></a>
                        <a href="#" class="text-white me-2"><i class="fab fa-instagram"></i></a>
                        <a href="#" class="text-white"><i class="fab fa-youtube"></i></a>
                    </div>
                </div>
                <div class="col-md-2 mb-4 mb-md-0">
                    <h5>Explorar</h5>
                    <ul class="list-unstyled">
                        <li><a href="#importancia" class="text-white">Importancia</a></li>
                        <li><a href="#tipos" class="text-white">Tipos</a></li>
                        <li><a href="#hotspots" class="text-white">Hotspots</a></li>
                        <li><a href="#amenazas" class="text-white">Amenazas</a></li>
                        <li><a href="#conservacion" class="text-white">Conservación</a></li>
                    </ul>
                </div>
                <div class="col-md-3 mb-4 mb-md-0">
                    <h5>Recursos</h5>
                    <ul class="list-unstyled">
                        <li><a href="#" class="text-white">Informes científicos</a></li>
                        <li><a href="#" class="text-white">Guía de especies</a></li>
                        <li><a href="#" class="text-white">Mapa de biodiversidad</a></li>
                        <li><a href="#" class="text-white">Programas educativos</a></li>
                    </ul>
                </div>
                <div class="col-md-3">
                    <h5>Contacto</h5>
                    <ul class="list-unstyled small">
                        <li><i class="fas fa-map-marker-alt me-2"></i> Calle Naturaleza 456, Barcelona</li>
                        <li><i class="fas fa-phone me-2"></i> +34 933 123 456</li>
                        <li><i class="fas fa-envelope me-2"></i> info@biodiversidadglobal.org</li>
                        <li><i class="fas fa-clock me-2"></i> L-V: 9:00-18:00</li>
                    </ul>
                </div>
            </div>
            <hr class="my-4">
            <div class="row">
                <div class="col-md-6 text-center text-md-start">
                    <p class="small mb-0">&copy; 2023 Biodiversidad Global. Todos los derechos reservados.</p>
                </div>
                <div class="col-md-6 text-center text-md-end">
                    <p class="small mb-0">
                        <a href="#" class="text-white">Política de privacidad</a> | 
                        <a href="#" class="text-white">Términos de uso</a> | 
                        <a href="#" class="text-white">Créditos</a>
                    </p>
                </div>
            </div>
        </div>
    </footer>

    <!-- Bootstrap JS -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0-alpha1/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
