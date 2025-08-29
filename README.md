<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>EcoMove - Mapa de Sustentabilidade</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #f0f2f5;
            color: #333;
            padding: 10px;
            height: 100vh;
            display: flex;
            flex-direction: column;
        }

        .container {
            width: 100%;
            max-width: 100%;
            flex: 1;
            display: flex;
            flex-direction: column;
        }

        header {
            text-align: center;
            margin-bottom: 15px;
            padding: 15px;
            background: linear-gradient(135deg, #2ecc71, #27ae60);
            border-radius: 12px;
            color: white;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }

        header h1 {
            margin-bottom: 8px;
            font-size: 1.8rem;
        }

        header p {
            opacity: 0.9;
            font-size: 0.95rem;
        }

        .tabs {
            display: flex;
            justify-content: space-between;
            margin-bottom: 15px;
            background: white;
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 2px 4px rgba(0,0,0,0.1);
        }

        .tab {
            flex: 1;
            padding: 12px;
            text-align: center;
            cursor: pointer;
            transition: background 0.3s;
            font-weight: bold;
        }

        .tab.active {
            background: #2ecc71;
            color: white;
        }

        .tab-content {
            display: none;
            flex: 1;
            overflow-y: auto;
        }

        .tab-content.active {
            display: block;
        }

        .search-box {
            display: flex;
            flex-direction: column;
            gap: 12px;
            margin-bottom: 15px;
        }

        #city-input {
            padding: 15px;
            border: 2px solid #ddd;
            border-radius: 8px;
            font-size: 16px;
            background: white;
        }

        #search-btn {
            padding: 15px;
            background: linear-gradient(135deg, #3498db, #2980b9);
            color: white;
            border: none;
            border-radius: 8px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            transition: transform 0.2s;
        }

        #search-btn:hover {
            transform: translateY(-2px);
        }

        #map {
            height: 350px;
            width: 100%;
            border-radius: 12px;
            border: 2px solid #ddd;
            margin-bottom: 15px;
            background: white;
        }

        .legend {
            background: white;
            padding: 15px;
            border-radius: 8px;
            margin-bottom: 15px;
            box-shadow: 0 2px 4px rgba(0,0,0,0.1);
        }

        .legend h3 {
            margin-bottom: 10px;
            color: #2c3e50;
            text-align: center;
        }

        .legend-item {
            display: flex;
            align-items: center;
            margin-bottom: 8px;
        }

        .legend-color {
            width: 20px;
            height: 20px;
            border-radius: 50%;
            margin-right: 10px;
        }

        .loader {
            border: 5px solid #f3f3f3;
            border-top: 5px solid #2ecc71;
            border-radius: 50%;
            width: 40px;
            height: 40px;
            animation: spin 1s linear infinite;
            margin: 20px auto;
            display: none;
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        .city-marker {
            background-color: #e74c3c;
        }

        .coleta-marker {
            background-color: #2ecc71;
        }

        .comunidade-marker {
            background-color: #3498db;
        }

        .recycling-guide {
            background: white;
            padding: 20px;
            border-radius: 12px;
            box-shadow: 0 2px 4px rgba(0,0,0,0.1);
            margin-bottom: 15px;
        }

        .recycling-guide h2 {
            text-align: center;
            color: #2c3e50;
            margin-bottom: 20px;
        }

        .recycling-item {
            display: flex;
            align-items: center;
            margin-bottom: 15px;
            padding: 12px;
            border-radius: 8px;
            background: #f8f9fa;
        }

        .recycling-color {
            width: 40px;
            height: 40px;
            border-radius: 8px;
            margin-right: 15px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 18px;
        }

        .recycling-info {
            flex: 1;
        }

        .recycling-info h3 {
            margin-bottom: 5px;
        }

        .blue { background-color: #3498db; }
        .green { background-color: #2ecc71; }
        .red { background-color: #e74c3c; }
        .yellow { background-color: #f1c40f; }
        .black { background-color: #34495e; }
        .orange { background-color: #e67e22; }
        .brown { background-color: #795548; }
        .white { background-color: #bdc3c7; color: #2c3e50; border: 1px solid #95a5a6; }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1><i class="fas fa-recycle"></i> EcoMove</h1>
            <p>Encontre pontos de coleta e iniciativas comunitárias sustentáveis</p>
        </header>

        <div class="tabs">
            <div class="tab active" data-tab="mapa">Mapa de Sustentabilidade</div>
            <div class="tab" data-tab="reciclagem">Como Reciclar</div>
        </div>

        <div class="tab-content active" id="mapa-tab">
            <div class="search-box">
                <input type="text" id="city-input" placeholder="Digite o nome da sua cidade...">
                <button id="search-btn"><i class="fas fa-search"></i> Buscar</button>
            </div>

            <div class="legend">
                <h3>Legenda do Mapa</h3>
                <div class="legend-item">
                    <div class="legend-color city-marker"></div>
                    <span>Centro da Cidade</span>
                </div>
                <div class="legend-item">
                    <div class="legend-color coleta-marker"></div>
                    <span>Ponto de Coleta</span>
                </div>
                <div class="legend-item">
                    <div class="legend-color comunidade-marker"></div>
                    <span>Iniciativa Comunitária</span>
                </div>
            </div>

            <div id="loader" class="loader"></div>
            <div id="map"></div>
        </div>

        <div class="tab-content" id="reciclagem-tab">
            <div class="recycling-guide">
                <h2><i class="fas fa-trash-alt"></i> Guia de Reciclagem</h2>
                
                <div class="recycling-item">
                    <div class="recycling-color blue"><i class="fas fa-box"></i></div>
                    <div class="recycling-info">
                        <h3>Azul - Papel/Papelão</h3>
                        <p>Jornais, revistas, caixas, embalagens, cartões, envelopes</p>
                    </div>
                </div>
                
                <div class="recycling-item">
                    <div class="recycling-color red"><i class="fas fa-wine-bottle"></i></div>
                    <div class="recycling-info">
                        <h3>Vermelho - Plástico</h3>
                        <p>Garrafas, embalagens, sacos, frascos, potes, tampas</p>
                    </div>
                </div>
                
                <div class="recycling-item">
                    <div class="recycling-color green"><i class="fas fa-glass"></i></div>
                    <div class="recycling-info">
                        <h3>Verde - Vidro</h3>
                        <p>Garrafas, potes, frascos, copos (sem cerâmica ou cristal)</p>
                    </div>
                </div>
                
                <div class="recycling-item">
                    <div class="recycling-color yellow"><i class="fas fa-cube"></i></div>
                    <div class="recycling-info">
                        <h3>Amarelo - Metal</h3>
                        <p>Latas, arames, pregos, tampas, ferragens, cobre, alumínio</p>
                    </div>
                </div>
                
                <div class="recycling-item">
                    <div class="recycling-color brown"><i class="fas fa-apple-alt"></i></div>
                    <div class="recycling-info">
                        <h3>Marrom - Orgânicos</h3>
                        <p>Restos de alimentos, cascas de frutas, legumes, folhas, grama</p>
                    </div>
                </div>
                
                <div class="recycling-item">
                    <div class="recycling-color black"><i class="fas fa-battery-full"></i></div>
                    <div class="recycling-info">
                        <h3>Preto - Eletrônicos/Pilhas</h3>
                        <p>Pilhas, baterias, celulares, computadores, eletrodomésticos</p>
                    </div>
                </div>
                
                <div class="recycling-item">
                    <div class="recycling-color orange"><i class="fas fa-prescription-bottle"></i></div>
                    <div class="recycling-info">
                        <h3>Laranja - Perigosos</h3>
                        <p>Lâmpadas, produtos químicos, remédios, óleos, tintas</p>
                    </div>
                </div>
                
                <div class="recycling-item">
                    <div class="recycling-color white"><i class="fas fa-tshirt"></i></div>
                    <div class="recycling-info">
                        <h3>Branco - Não Recicláveis</h3>
                        <p>Adesivos, espuma, acrílico, fotos, espelhos, cerâmicas</p>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
    <script>
        // Banco de dados com os pontos oficiais de Feira de Santana
        const ecoPontosDB = {
            "feira de santana": [
                // Pontos de Coleta Oficiais
                {
                    name: "Ecoponto - Rua Professor Mário Lago (Jardim Acácia)",
                    lat: -12.237556,
                    lon: -38.971056,
                    type: "Ponto de Coleta",
                    category: "coleta",
                    details: "Ponto oficial da Prefeitura Municipal/SEMAM"
                },
                {
                    name: "Ecoponto - Avenida José Lélis (Baraúna)",
                    lat: -12.190389,
                    lon: -38.968667,
                    type: "Ponto de Coleta",
                    category: "coleta",
                    details: "Ponto oficial da Prefeitura Municipal/SEMAM"
                },
                {
                    name: "Ecoponto - Avenida Maria Quitéria (Caseb)",
                    lat: -12.261222,
                    lon: -38.960278,
                    type: "Ponto de Coleta",
                    category: "coleta",
                    details: "Ponto oficial da Prefeitura Municipal/SEMAM"
                },
                {
                    name: "Ecoponto - Rua Castro Alves (Kalilândia)",
                    lat: -12.280611,
                    lon: -38.940556,
                    type: "Ponto de Coleta",
                    category: "coleta",
                    details: "Ponto oficial da Prefeitura Municipal/SEMAM"
                },
                {
                    name: "Ecoponto - Avenida Fraternidade (Sobradinho)",
                    lat: -12.253889,
                    lon: -38.990167,
                    type: "Ponto de Coleta",
                    category: "coleta",
                    details: "Ponto oficial da Prefeitura Municipal/SEMAM"
                },
                {
                    name: "Ecoponto - Rua Barra do Mendes (Muchila)",
                    lat: -12.231889,
                    lon: -38.928611,
                    type: "Ponto de Coleta",
                    category: "coleta",
                    details: "Ponto oficial da Prefeitura Municipal/SEMAM"
                },
                {
                    name: "Ecoponto - Avenida Artêmia Pires (Tomba)",
                    lat: -12.216278,
                    lon: -38.983111,
                    type: "Ponto de Coleta",
                    category: "coleta",
                    details: "Ponto oficial da Prefeitura Municipal/SEMAM"
                },
                {
                    name: "Ecoponto - Rua Doutor José Carlos (Pampalona)",
                    lat: -12.241222,
                    lon: -38.932500,
                    type: "Ponto de Coleta",
                    category: "coleta",
                    details: "Ponto oficial da Prefeitura Municipal/SEMAM"
                },
                {
                    name: "Ecoponto - Rua Doutor Airton Rios (Jardim Cruzeiro)",
                    lat: -12.273194,
                    lon: -38.930278,
                    type: "Ponto de Coleta",
                    category: "coleta",
                    details: "Ponto oficial da Prefeitura Municipal/SEMAM"
                },
                
                // Iniciativas Comunitárias
                {
                    name: "ACCMAFA - Ass. dos Catadores de Materiais Recicláveis",
                    lat: -12.223278,
                    lon: -38.920861,
                    type: "Iniciativa Comunitária",
                    category: "comunidade",
                    details: "Rua da Matinha, s/n - Bairro Queimadinha. Informações: (75) 3602-9700"
                },
                {
                    name: "Cooperativa de Reciclagem",
                    lat: -12.168611,
                    lon: -38.966667,
                    type: "Iniciativa Comunitária",
                    category: "comunidade",
                    details: "Av. João Durval Carneiro, 3665 - Brasília. Informações: (75) 3602-9700"
                }
            ]
        };

        // Função para normalizar o nome da cidade
        function normalizarNomeCidade(nome) {
            return nome.normalize("NFD").replace(/[\u0300-\u036f]/g, "").toLowerCase().trim();
        }

        // Ícones personalizados
        function createCustomIcon(color) {
            return new L.Icon({
                iconUrl: `https://raw.githubusercontent.com/pointhi/leaflet-color-markers/master/img/marker-icon-2x-${color}.png`,
                shadowUrl: 'https://cdnjs.cloudflare.com/ajax/libs/leaflet/0.7.7/images/marker-shadow.png',
                iconSize: [25, 41],
                iconAnchor: [12, 41],
                popupAnchor: [1, -34],
                shadowSize: [41, 41]
            });
        }

        // Espera o carregamento da página
        document.addEventListener('DOMContentLoaded', function() {
            const searchBtn = document.getElementById('search-btn');
            const cityInput = document.getElementById('city-input');
            const mapDiv = document.getElementById('map');
            const loader = document.getElementById('loader');
            const tabs = document.querySelectorAll('.tab');
            const tabContents = document.querySelectorAll('.tab-content');

            let map = null;
            let markers = [];

            // Configuração das abas
            tabs.forEach(tab => {
                tab.addEventListener('click', () => {
                    const tabId = tab.getAttribute('data-tab');
                    
                    // Remove a classe active de todas as abas e conteúdos
                    tabs.forEach(t => t.classList.remove('active'));
                    tabContents.forEach(tc => tc.classList.remove('active'));
                    
                    // Adiciona a classe active à aba e conteúdo clicados
                    tab.classList.add('active');
                    document.getElementById(`${tabId}-tab`).classList.add('active');
                });
            });

            // Inicializa o mapa vazio
            map = L.map('map').setView([-12.2667, -38.9667], 12); // Coordenadas de Feira de Santana
            L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
                attribution: '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors'
            }).addTo(map);

            // Adiciona os pontos de Feira de Santana automaticamente
            adicionarPontosFeiraDeSantana();

            searchBtn.addEventListener('click', function() {
                const cityName = cityInput.value.trim();
                const cityNameNormalized = normalizarNomeCidade(cityName);

                if (cityName === '') {
                    alert('Por favor, digite o nome de uma cidade!');
                    return;
                }

                loader.style.display = 'block';
                mapDiv.style.opacity = '0.5';

                fetch(`https://nominatim.openstreetmap.org/search?format=json&q=${encodeURIComponent(cityName)}&limit=1`)
                    .then(response => response.json())
                    .then(data => {
                        if (data.length === 0) {
                            alert('Cidade não encontrada. Tente digitar novamente.');
                            loader.style.display = 'none';
                            mapDiv.style.opacity = '1';
                            return;
                        }

                        const lat = parseFloat(data[0].lat);
                        const lon = parseFloat(data[0].lon);

                        // Limpar marcadores antigos
                        markers.forEach(marker => map.removeLayer(marker));
                        markers = [];

                        // Centralizar o mapa na cidade
                        map.setView([lat, lon], 13);

                        // Adicionar marcador central da cidade (vermelho)
                        const cityMarker = L.marker([lat, lon], { 
                            icon: createCustomIcon('red') 
                        }).addTo(map);
                        cityMarker.bindPopup(`
                            <div style="text-align: center;">
                                <b>${cityName.toUpperCase()}</b><br>
                                <small>Centro da Cidade</small>
                            </div>
                        `).openPopup();
                        markers.push(cityMarker);

                        // Verificar pontos no banco de dados
                        const pontosDaCidade = ecoPontosDB[cityNameNormalized];

                        if (pontosDaCidade && pontosDaCidade.length > 0) {
                            pontosDaCidade.forEach(ponto => {
                                let icon;
                                if (ponto.category === 'coleta') {
                                    icon = createCustomIcon('green'); // Verde para coleta
                                } else {
                                    icon = createCustomIcon('blue'); // Azul para comunidade
                                }

                                const marker = L.marker([ponto.lat, ponto.lon], { icon: icon }).addTo(map);
                                marker.bindPopup(`
                                    <div style="min-width: 200px;">
                                        <h4 style="margin: 0 0 8px 0; color: ${ponto.category === 'coleta' ? '#27ae60' : '#2980b9'};">
                                            ${ponto.name}
                                        </h4>
                                        <p style="margin: 0 0 8px 0; font-weight: bold;">${ponto.type}</p>
                                        <p style="margin: 0; font-size: 14px;">${ponto.details}</p>
                                    </div>
                                `);
                                markers.push(marker);
                            });
                        } else {
                            // Pontos aleatórios para outras cidades
                            for (let i = 0; i < 4; i++) {
                                const offsetLat = lat + (Math.random() - 0.5) * 0.03;
                                const offsetLon = lon + (Math.random() - 0.5) * 0.03;
                                const isColeta = Math.random() > 0.5;
                                
                                const icon = isColeta ? createCustomIcon('green') : createCustomIcon('blue');
                                const type = isColeta ? 'Ponto de Coleta' : 'Iniciativa Comunitária';
                                
                                const marker = L.marker([offsetLat, offsetLon], { icon: icon }).addTo(map);
                                marker.bindPopup(`
                                    <div style="min-width: 200px;">
                                        <h4 style="margin: 0 0 8px 0; color: ${isColeta ? '#27ae60' : '#2980b9'};">
                                            ${type} #${i+1}
                                        </h4>
                                        <p style="margin: 0; font-size: 14px;">Local simulado para demonstração</p>
                                    </div>
                                `);
                                markers.push(marker);
                            }
                        }

                        loader.style.display = 'none';
                        mapDiv.style.opacity = '1';

                    })
                    .catch(error => {
                        console.error('Erro:', error);
                        alert('Ocorreu um erro ao buscar a cidade.');
                        loader.style.display = 'none';
                        mapDiv.style.opacity = '1';
                    });
            });

            // Função para adicionar os pontos de Feira de Santana automaticamente
            function adicionarPontosFeiraDeSantana() {
                const pontos = ecoPontosDB["feira de santana"];
                
                pontos.forEach(ponto => {
                    let icon;
                    if (ponto.category === 'coleta') {
                        icon = createCustomIcon('green'); // Verde para coleta
                    } else {
                        icon = createCustomIcon('blue'); // Azul para comunidade
                    }

                    const marker = L.marker([ponto.lat, ponto.lon], { icon: icon }).addTo(map);
                    marker.bindPopup(`
                        <div style="min-width: 200px;">
                            <h4 style="margin: 0 0 8px 0; color: ${ponto.category === 'coleta' ? '#27ae60' : '#2980b9'};">
                                ${ponto.name}
                            </h4>
                            <p style="margin: 0 0 8px 0; font-weight: bold;">${ponto.type}</p>
                            <p style="margin: 0; font-size: 14px;">${ponto.details}</p>
                        </div>
                    `);
                    markers.push(marker);
                });
            }

            // Focar no input quando a página carregar
            cityInput.focus();
        });
    </script>
</body>
</html>
