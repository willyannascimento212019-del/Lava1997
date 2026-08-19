# Lava rapido
Divulgar serviço 
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title id="page-title">Lava Jato do William - Controle</title>
    <style>
        body { 
            font-family: Arial, sans-serif; 
            margin: 0; 
            padding: 20px; 
            background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)), url('https://images.unsplash.com/photo-1520340356584-f9917d1eea6f?q=80&w=1920&auto=format&fit=crop');
            background-size: cover;
            background-position: center;
            background-attachment: fixed;
            min-height: 100vh;
            color: #333;
        }
        .container {
            max-width: 900px;
            margin: auto;
        }
        .header-box {
            text-align: center;
            margin-bottom: 20px;
        }
        h1 { 
            color: white; 
            text-shadow: 2px 2px 4px rgba(0,0,0,0.7);
            margin: 0 0 10px 0;
        }
        .btn-mudar-nome {
            background-color: rgba(255, 255, 255, 0.2);
            color: white;
            border: 1px solid white;
            padding: 5px 15px;
            border-radius: 4px;
            cursor: pointer;
            font-size: 14px;
            font-weight: bold;
        }
        .btn-mudar-nome:hover {
            background-color: rgba(255, 255, 255, 0.4);
        }
        .form-group { 
            margin-bottom: 15px; 
            background: rgba(255, 255, 255, 0.95); 
            padding: 20px; 
            border-radius: 8px; 
            box-shadow: 0 4px 8px rgba(0,0,0,0.3); 
        }
        input[type="text"], input[type="time"], select { 
            padding: 10px; 
            width: 100%; 
            box-sizing: border-box; 
            margin-top: 5px; 
            margin-bottom: 10px; 
            border: 1px solid #ccc; 
            border-radius: 4px; 
        }
        .checkbox-group { 
            display: flex; 
            flex-wrap: wrap; 
            gap: 15px; 
            margin-top: 5px; 
            margin-bottom: 15px; 
        }
        .checkbox-group label { 
            font-weight: normal; 
            cursor: pointer; 
            display: flex; 
            align-items: center; 
            gap: 5px; 
            color: #333;
        }
        button { 
            background-color: #28a745; 
            color: white; 
            border: none; 
            cursor: pointer; 
            font-size: 16px; 
            padding: 12px; 
            width: 100%; 
            border-radius: 4px; 
            font-weight: bold;
        }
        button:hover { background-color: #218838; }
        .table-container {
            background: rgba(255, 255, 255, 0.95);
            padding: 15px;
            border-radius: 8px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.3);
            overflow-x: auto;
        }
        table { 
            width: 100%; 
            border-collapse: collapse; 
        }
        th, td { 
            border: 1px solid #ddd; 
            padding: 12px; 
            text-align: left; 
            font-size: 13px;
        }
        th { background-color: #333; color: white; }
        label { font-weight: bold; color: #444; font-size: 14px; }
        .btn-zap {
            background-color: #25d366;
            color: white;
            padding: 6px 10px;
            border-radius: 4px;
            text-decoration: none;
            font-weight: bold;
            display: inline-block;
            font-size: 11px;
            margin-top: 2px;
            margin-right: 2px;
        }
        .btn-zap:hover { background-color: #1ebe5d; }
        .share-box {
            background: #e9ecef;
            padding: 15px;
            border-radius: 6px;
            margin-bottom: 20px;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header-box">
            <h1 id="tituloLavaJato">Lava Jato do William</h1>
            <button class="btn-mudar-nome" onclick="mudarNome()">✏️ Alterar Nome do Lava Jato</button>
        </div>

        <div id="app">
            <div class="form-group share-box">
                <label>🌐 Link do Aplicativo / Site (Cole aqui o link do seu site hospedado):</label>
                <input type="text" id="appLink" placeholder="Ex: https://seu-site.netlify.app">
                <button class="btn-share-site" onclick="enviarLinkApp()" style="background-color: #007bff; margin-top: 5px; border:none; color:white; padding:10px; border-radius:4px; font-weight:bold; cursor:pointer; width:100%;">📲 Enviar Link do Aplicativo via WhatsApp</button>
            </div>

            <div class="form-group">
                <h3>Novo Agendamento / Registro</h3>
                <label>Nome do Cliente:</label>
                <input type="text" id="cliente" placeholder="Ex: João da Silva">

                <label>WhatsApp do Cliente (com DDD):</label>
                <input type="text" id="whatsapp" placeholder="Ex: 11999999999">

                <label>Localização / Endereço para Buscar:</label>
                <input type="text" id="localizacao" placeholder="Ex: Rua das Flores, 123 ou link do Google Maps">

                <label>Horário Disponível para Buscar:</label>
                <input type="time" id="horario">

                <label>Tipo de Veículo:</label>
                <select id="tipoVeiculo">
                    <option value="Carro">Carro</option>
                    <option value="Moto">Moto</option>
                </select>

                <label>Placa:</label>
                <input type="text" id="placa" placeholder="Ex: ABC-1234">

                <label>Modelo e Cor:</label>
                <input type="text" id="modelo" placeholder="Ex: Onix Prata">

                <label>Serviços Desejados (Marque quantos quiser):</label>
                <div class="checkbox-group">
                    <label><input type="checkbox" name="servico" value="Lavagem Simples"> Lavagem Simples</label>
                    <label><input type="checkbox" name="servico" value="Lavagem Completa"> Lavagem Completa</label>
                    <label><input type="checkbox" name="servico" value="Polimento"> Polimento</label>
                    <label><input type="checkbox" name="servico" value="Ducha"> Ducha</label>
                    <label><input type="checkbox" name="servico" value="Higienização de Bancos"> Higienização de Bancos</label>
                </div>

                <button onclick="adicionarCarro()">Registrar Agendamento e Enviar WhatsApp</button>
            </div>

            <div class="table-container">
                <table id="tabelaCarros">
                    <thead>
                        <tr>
                            <th>Cliente / WhatsApp</th>
                            <th>Busca / Local</th>
                            <th>Veículo & Serviços</th>
                            <th>Status</th>
                            <th>Ações</th>
                        </tr>
                    </thead>
                    <tbody id="listaCarros"></tbody>
                </table>
            </div>
        </div>
    </div>

    <script>
        let nomeLavaJato = localStorage.getItem('nome_lava_jato') || 'Lava Jato do William';
        document.getElementById('tituloLavaJato').innerText = nomeLavaJato;
        document.getElementById('page-title').innerText = nomeLavaJato + ' - Controle';

        let savedLink = localStorage.getItem('app_link_url') || window.location.href;
        document.getElementById('appLink').value = savedLink;

        function mudarNome() {
            let novoNome = prompt('Digite o novo nome do seu Lava Jato:', nomeLavaJato);
            if (novoNome && novoNome.trim() !== '') {
                nomeLavaJato = novoNome.trim();
                localStorage.setItem('nome_lava_jato', nomeLavaJato);
                document.getElementById('tituloLavaJato').innerText = nomeLavaJato;
                document.getElementById('page-title').innerText = nomeLavaJato + ' - Controle';
            }
        }

        function enviarLinkApp() {
            let appUrl = document.getElementById('appLink').value.trim();
            localStorage.setItem('app_link_url', appUrl);

            let tel = prompt('Digite o WhatsApp do cliente para enviar o link do aplicativo (com DDD):');
            if (!tel) return;
            let zapClean = tel.replace(/\D/g, '');
            let msg = encodeURIComponent(`Olá! Aqui é do *${nomeLavaJato}* 🚗✨. Acesse nosso sistema de atendimento e agendamento por este link: ${appUrl}`);
            window.open(`https://wa.me/55${zapClean}?text=${msg}`, '_blank');
        }

        let carros = JSON.parse(localStorage.getItem('carros_william_v7')) || [];

        function renderizar() {
            const corpo = document.getElementById('listaCarros');
            corpo.innerHTML = '';
            carros.forEach((carro, index) => {
                let zapClean = carro.whatsapp.replace(/\D/g, '');
                let mensagemZap = encodeURIComponent(`Olá ${carro.cliente}, aqui é do *${nomeLavaJato}*! 🚗✨ Confirmamos seu agendamento para buscar o veículo *${carro.modelo}* (${carro.placa}) às *${carro.horario || 'Combinado'}*. Local: *${carro.localizacao}*. Serviços: *${carro.servicos.join(', ')}*.`);
                let linkZap = `https://wa.me/55${zapClean}?text=${mensagemZap}`;
                let linkMapa = carro.localizacao.startsWith('http') ? carro.localizacao : `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(carro.localizacao)}`;

                corpo.innerHTML += `<tr>
                    <td><b>${carro.cliente}</b><br><a href="${linkZap}" target="_blank" class="btn-zap">💬 WhatsApp</a></td>
                    <td>⏰ ${carro.horario || 'Não inf.'}<br>📍 <a href="${linkMapa}" target="_blank">Ver Local</a></td>
                    <td><b>${carro.tipo}</b> - ${carro.placa}<br><small>${carro.modelo}</small><br><i>${carro.servicos.join(', ')}</i></td>
                    <td><b>${carro.status}</b></td>
                    <td>
                        ${carro.status === 'Na Fila' ? `<button onclick="atualizar(${index}, 'Lavando')" style="background-color: #007bff; padding: 5px; width: auto; font-size: 11px; margin-bottom: 2px;">Iniciar</button>` : ''}
                        ${carro.status === 'Lavando' ? `<button onclick="atualizar(${index}, 'Pronto')" style="background-color: #ffc107; color: black; padding: 5px; width: auto; font-size: 11px; margin-bottom: 2px;">Pronto</button>` : ''}
                        ${carro.status === 'Pronto' ? `<button onclick="remover(${index})" style="background-color: #dc3545; padding: 5px; width: auto; font-size: 11px; margin-bottom: 2px;">Finalizar</button>` : ''}
                    </td>
                </tr>`;
            });
        }

        function adicionarCarro() {
            const cliente = document.getElementById('cliente').value;
            const whatsapp = document.getElementById('whatsapp').value;
            const localizacao = document.getElementById('localizacao').value;
            const horario = document.getElementById('horario').value;
            const tipo = document.getElementById('tipoVeiculo').value;
            const placa = document.getElementById('placa').value.toUpperCase();
            const modelo = document.getElementById('modelo').value;
            
            const checkboxes = document.querySelectorAll('input[name="servico"]:checked');
            let servicos = [];
            checkboxes.forEach((cb) => {
                servicos.push(cb.value);
            });

            if(!cliente) return alert('Por favor, informe o nome do cliente!');
            if(!whatsapp) return alert('Por favor, informe o WhatsApp do cliente!');
            if(!placa) return alert('Por favor, informe a placa do veículo!');
            if(servicos.length === 0) return alert('Selecione pelo menos um serviço!');

            carros.push({cliente, whatsapp, localizacao, horario, tipo, placa, modelo, servicos, status: 'Na Fila'});
            localStorage.setItem('carros_william_v7', JSON.stringify(carros));
            
            document.getElementById('cliente').value = '';
            document.getElementById('whatsapp').value = '';
            document.getElementById('localizacao').value = '';
            document.getElementById('horario').value = '';
            document.getElementById('placa').value = '';
            document.getElementById('modelo').value = '';
            checkboxes.forEach(cb => cb.checked = false);

            renderizar();

            let zapClean = whatsapp.replace(/\D/g, '');
            let mensagemZap = encodeURIComponent(`Olá ${cliente}, aqui é do *${nomeLavaJato}*! 🚗✨ Confirmamos o agendamento para buscar seu ${modelo} (${placa}) às ${horario || 'combinado'}. Endereço: ${localizacao}. Serviços: ${servicos.join(', ')}. Já estamos a caminho ou prontos para atendê-lo!`);
            window.open(`https://wa.me/55${zapClean}?text=${mensagemZap}`, '_blank');
        }

        function atualizar(index, novoStatus) {
            carros[index].status = novoStatus;
            localStorage.setItem('carros_william_v7', JSON.stringify(carros));
            renderizar();
        }

        function remover(index) {
            carros.splice(index, 1);
            localStorage.setItem('carros_william_v7', JSON.stringify(carros));
            renderizar();
        }

        renderizar();
    </script>
</body>
</html>
