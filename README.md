<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title id="page-title">Lava Jato - Agendamento</title>
    <style>
        :root {
            --bg-gradient: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)), url('https://images.unsplash.com/photo-1520340356584-f9917d1eea6f?q=80&w=1920&auto=format&fit=crop');
            --card-bg: rgba(255, 255, 255, 0.95);
            --text-color: #333;
            --table-head: #333;
        }
        .dark-mode {
            --bg-gradient: linear-gradient(rgba(0,0,0,0.85), rgba(0,0,0,0.85)), url('https://images.unsplash.com/photo-1520340356584-f9917d1eea6f?q=80&w=1920&auto=format&fit=crop');
            --card-bg: rgba(30, 30, 30, 0.95);
            --text-color: #f1f1f1;
            --table-head: #111;
        }
        body { 
            font-family: Arial, sans-serif; 
            margin: 0; 
            padding: 20px; 
            background: var(--bg-gradient);
            background-size: cover;
            background-position: center;
            background-attachment: fixed;
            min-height: 100vh;
            color: var(--text-color);
            transition: background 0.3s, color 0.3s;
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
        .top-btns {
            display: flex;
            justify-content: center;
            gap: 10px;
            flex-wrap: wrap;
            margin-bottom: 15px;
        }
        .btn-custom {
            background-color: rgba(255, 255, 255, 0.2);
            color: white;
            border: 1px solid white;
            padding: 6px 15px;
            border-radius: 4px;
            cursor: pointer;
            font-size: 13px;
            font-weight: bold;
        }
        .btn-custom:hover {
            background-color: rgba(255, 255, 255, 0.4);
        }
        .dashboard-stats {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            margin-bottom: 20px;
        }
        .stat-card {
            background: var(--card-bg);
            padding: 15px;
            border-radius: 8px;
            text-align: center;
            box-shadow: 0 4px 8px rgba(0,0,0,0.3);
        }
        .stat-card h4 { margin: 0 0 5px 0; font-size: 13px; color: #666; }
        .dark-mode .stat-card h4 { color: #aaa; }
        .stat-card span { font-size: 20px; font-weight: bold; color: #28a745; }
        .form-group { 
            margin-bottom: 15px; 
            background: var(--card-bg); 
            padding: 20px; 
            border-radius: 8px; 
            box-shadow: 0 4px 8px rgba(0,0,0,0.3); 
        }
        input[type="text"], input[type="time"], input[type="number"], select { 
            padding: 10px; 
            width: 100%; 
            box-sizing: border-box; 
            margin-top: 5px; 
            margin-bottom: 10px; 
            border: 1px solid #ccc; 
            border-radius: 4px; 
            background: #fff;
            color: #333;
        }
        .dark-mode input, .dark-mode select {
            background: #2a2a2a;
            color: #fff;
            border-color: #444;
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
        }
        button.main-btn { 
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
        button.main-btn:hover { background-color: #218838; }
        .table-container {
            background: var(--card-bg);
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
            padding: 10px; 
            text-align: left; 
            font-size: 12px;
        }
        .dark-mode th, .dark-mode td { border-color: #444; }
        th { background-color: var(--table-head); color: white; }
        label { font-weight: bold; font-size: 13px; }
        .btn-zap {
            background-color: #25d366;
            color: white;
            padding: 5px 8px;
            border-radius: 4px;
            text-decoration: none;
            font-weight: bold;
            display: inline-block;
            font-size: 11px;
            margin-top: 2px;
        }
        .btn-zap:hover { background-color: #1ebe5d; }
        .share-box {
            background: rgba(0,0,0,0.05);
            padding: 15px;
            border-radius: 6px;
            margin-bottom: 15px;
        }
        .dark-mode .share-box { background: rgba(255,255,255,0.05); }
        .nav-switch {
            text-align: center;
            margin-top: 30px;
            margin-bottom: 20px;
        }
        .nav-switch a {
            color: white;
            text-decoration: underline;
            cursor: pointer;
            font-size: 14px;
            background: rgba(0,0,0,0.4);
            padding: 8px 15px;
            border-radius: 20px;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header-box">
            <h1 id="tituloLavaJato">Lava Jato</h1>
            <p id="subtituloTopo" style="color: #eee; margin: 0 0 10px 0; font-size: 14px;">Solicite seu orçamento e agendamento de forma rápida!</p>
            <div class="top-btns">
                <button class="btn-custom" id="btnModoAdminHeader" onclick="alternarParaAdmin()" style="display:none;">⚙️ Painel do Dono</button>
                <button class="btn-custom" onclick="toggleDarkMode()">🌓 Tema</button>
            </div>
        </div>

        <!-- TELA DO CLIENTE -->
        <div id="painelCliente">
            <div class="form-group">
                <h3 style="margin-top:0; color:#28a745;">Solicitar Orçamento / Agendamento</h3>
                
                <label>Seu Nome Completo:</label>
                <input type="text" id="cliNome" placeholder="Ex: Maria Oliveira">

                <label>Seu WhatsApp (com DDD):</label>
                <input type="text" id="cliZap" placeholder="Ex: 11999999999">

                <label>Endereço ou Local para Buscar o Veículo:</label>
                <input type="text" id="cliLocal" placeholder="Ex: Rua Principal, 45">

                <div style="display: flex; gap: 10px;">
                    <div style="flex:1;">
                        <label>Melhor Horário:</label>
                        <input type="time" id="cliHorario">
                    </div>
                    <div style="flex:1;">
                        <label>Turno Desejado:</label>
                        <select id="cliTurno">
                            <option value="Manhã">Manhã</option>
                            <option value="Tarde">Tarde</option>
                            <option value="Noite">Noite</option>
                        </select>
                    </div>
                </div>

                <label>Tipo de Veículo:</label>
                <select id="cliTipoVeiculo">
                    <option value="Carro">Carro</option>
                    <option value="Moto">Moto</option>
                    <option value="Caminhonete/SUV">Caminhonete / SUV</option>
                </select>

                <div style="display: flex; gap: 10px;">
                    <div style="flex:1;">
                        <label>Placa do Veículo:</label>
                        <input type="text" id="cliPlaca" placeholder="Ex: ABC-1234">
                    </div>
                    <div style="flex:1;">
                        <label>Modelo e Cor:</label>
                        <input type="text" id="cliModelo" placeholder="Ex: Corolla Branco">
                    </div>
                </div>

                <label>Serviços Desejados:</label>
                <div class="checkbox-group">
                    <label><input type="checkbox" name="cliServico" value="Lavagem Simples" data-valor="30"> Lavagem Simples (R$ 30)</label>
                    <label><input type="checkbox" name="cliServico" value="Lavagem Completa" data-valor="50"> Lavagem Completa (R$ 50)</label>
                    <label><input type="checkbox" name="cliServico" value="Polimento" data-valor="100"> Polimento (R$ 100)</label>
                    <label><input type="checkbox" name="cliServico" value="Ducha" data-valor="20"> Ducha (R$ 20)</label>
                    <label><input type="checkbox" name="cliServico" value="Higienização de Bancos" data-valor="120"> Higienização (R$ 120)</label>
                </div>

                <label>Orçamento Estimado (R$):</label>
                <input type="text" id="cliValorTotal" readonly value="R$ 0,00" style="background:#e9ecef; font-weight:bold; color:#28a745;">

                <button class="main-btn" onclick="enviarOrcamentoWhatsApp()">💬 Enviar Pedido / Orçamento via WhatsApp</button>
            </div>
        </div>

        <!-- TELA DO ADMINISTRADOR (Protegida por senha) -->
        <div id="painelAdmin" style="display:none;">
            <div class="dashboard-stats">
                <div class="stat-card">
                    <h4>Faturamento Hoje</h4>
                    <span id="faturamentoHoje">R$ 0,00</span>
                </div>
                <div class="stat-card">
                    <h4>Carros na Fila</h4>
                    <span id="totalFila" style="color: #007bff;">0</span>
                </div>
                <div class="stat-card">
                    <h4>Total Prontos</h4>
                    <span id="totalProntos" style="color: #ffc107;">0</span>
                </div>
            </div>

            <div class="form-group share-box">
                <label>🌐 Link do Aplicativo para Enviar ao Cliente:</label>
                <input type="text" id="appLink" placeholder="Ex: https://seu-site.netlify.app">
                <button onclick="enviarLinkApp()" style="background-color: #007bff; margin-top: 5px; border:none; color:white; padding:10px; border-radius:4px; font-weight:bold; cursor:pointer; width:100%;">📲 Enviar Link do Aplicativo via WhatsApp</button>
            </div>

            <div class="form-group">
                <h3>Adicionar Novo Agendamento Manualmente</h3>
                <label>WhatsApp do Cliente:</label>
                <input type="text" id="whatsapp" placeholder="Ex: 11999999999">
                <label>Nome:</label>
                <input type="text" id="cliente" placeholder="Nome">
                <label>Local:</label>
                <input type="text" id="localizacao" placeholder="Endereço">
                <div style="display: flex; gap: 10px;">
                    <div style="flex:1;"><label>Horário:</label><input type="time" id="horario"></div>
                    <div style="flex:1;"><label>Turno:</label><select id="turno"><option value="Manhã">Manhã</option><option value="Tarde">Tarde</option><option value="Noite">Noite</option></select></div>
                </div>
                <label>Veículo / Placa / Modelo:</label>
                <input type="text" id="tipoVeiculo" value="Carro">
                <input type="text" id="placa" placeholder="Placa">
                <input type="text" id="modelo" placeholder="Modelo">
                <label>Serviços:</label>
                <div class="checkbox-group">
                    <label><input type="checkbox" name="servico" value="Lavagem Simples" data-valor="30"> Lavagem Simples</label>
                    <label><input type="checkbox" name="servico" value="Lavagem Completa" data-valor="50"> Lavagem Completa</label>
                    <label><input type="checkbox" name="servico" value="Polimento" data-valor="100"> Polimento</label>
                    <label><input type="checkbox" name="servico" value="Ducha" data-valor="20"> Ducha</label>
                    <label><input type="checkbox" name="servico" value="Higienização de Bancos" data-valor="120"> Higienização</label>
                </div>
                <label>Valor (R$):</label><input type="number" id="valorTotal" step="0.01">
                <label>Pagamento:</label>
                <select id="formaPagamento"><option value="Pix">Pix</option><option value="Dinheiro">Dinheiro</option><option value="Cartão">Cartão</option><option value="Fiado">Fiado</option></select>
                <button class="main-btn" onclick="adicionarCarroAdmin()">Registrar no Sistema</button>
            </div>

            <div class="table-container">
                <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 10px;">
                    <h3 style="margin:0;">Controle de Atendimentos</h3>
                    <select id="filtroTurno" onchange="renderizarAdmin()" style="width: 150px; margin:0; padding: 5px;">
                        <option value="Todos">Todos os Turnos</option>
                        <option value="Manhã">Manhã</option>
                        <option value="Tarde">Tarde</option>
                        <option value="Noite">Noite</option>
                    </select>
                </div>
                <table id="tabelaCarros">
                    <thead>
                        <tr>
                            <th>Cliente / Contato</th>
                            <th>Busca / Turno</th>
                            <th>Veículo & Serviços</th>
                            <th>Pagamento / Valor</th>
                            <th>Status</th>
                            <th>Ações</th>
                        </tr>
                    </thead>
                    <tbody id="listaCarros"></tbody>
                </table>
            </div>
            
            <div style="text-align: center; margin-top: 15px;">
                <button onclick="voltarModoCliente()" style="background:#6c757d; color:white; border:none; padding:8px 15px; border-radius:4px; cursor:pointer; font-weight:bold;">Voltar para a Tela do Cliente</button>
            </div>
        </div>

        <div class="nav-switch" id="rodapeSwitch">
            <a onclick="tentarEntrarAdmin()">🔐 Acesso Administrativo (Dono)</a>
        </div>
    </div>

    <script>
        let nomeLavaJato = localStorage.getItem('nome_lava_jato') || 'Lava Jato';
        document.getElementById('tituloLavaJato').innerText = nomeLavaJato;
        document.getElementById('page-title').innerText = nomeLavaJato + ' - Agendamento';

        let savedLink = localStorage.getItem('app_link_url') || window.location.href;
        if(document.getElementById('appLink')) document.getElementById('appLink').value = savedLink;

        if(localStorage.getItem('dark_mode') === 'true') {
            document.body.classList.add('dark-mode');
        }

        function toggleDarkMode() {
            document.body.classList.toggle('dark-mode');
            localStorage.setItem('dark_mode', document.body.classList.contains('dark-mode'));
        }

        const checkboxesCli = document.querySelectorAll('input[name="cliServico"]');
        checkboxesCli.forEach(cb => {
            cb.addEventListener('change', () => {
                let total = 0;
                checkboxesCli.forEach(item => {
                    if(item.checked) total += parseFloat(item.getAttribute('data-valor') || 0);
                });
                document.getElementById('cliValorTotal').value = `R$ ${total.toFixed(2)}`;
            });
        });

        function enviarOrcamentoWhatsApp() {
            const nome = document.getElementById('cliNome').value.trim();
            const zap = document.getElementById('cliZap').value.trim();
            const local = document.getElementById('cliLocal').value.trim();
            const horario = document.getElementById('cliHorario').value;
            const turno = document.getElementById('cliTurno').value;
            const tipo = document.getElementById('cliTipoVeiculo').value;
            const placa = document.getElementById('cliPlaca').value.toUpperCase().trim();
            const modelo = document.getElementById('cliModelo').value.trim();
            
            let servicos = [];
            let total = 0;
            checkboxesCli.forEach(cb => {
                if(cb.checked) {
                    servicos.push(cb.value);
                    total += parseFloat(cb.getAttribute('data-valor') || 0);
                }
            });

            if(!nome) return alert('Por favor, digite o seu nome!');
            if(!zap) return alert('Por favor, informe seu número de WhatsApp!');
            if(!placa) return alert('Por favor, informe a placa do veículo!');
            if(servicos.length === 0) return alert('Selecione pelo menos um serviço!');

            let mensagem = encodeURIComponent(`Olá! Gostaria de solicitar um orçamento / agendamento no *${nomeLavaJato}*:\n\n👤 *Cliente:* ${nome}\n🚗 *Veículo:* ${modelo} (${tipo} - Placa: ${placa})\n📍 *Local p/ Buscar:* ${local}\n⏰ *Horário/Turno:* ${horario || 'Combinar'} (${turno})\n🧽 *Serviços:* ${servicos.join(', ')}\n💰 *Valor Estimado:* R$ ${total.toFixed(2)}`);

            window.open(`https://wa.me/?text=${mensagem}`, '_blank');
        }

        function tentarEntrarAdmin() {
            let senha = prompt('Digite a senha de administrador (Dono):');
            if(senha === '1234' || senha === 'admin') {
                document.getElementById('painelCliente').style.display = 'none';
                document.getElementById('painelAdmin').style.display = 'block';
                document.getElementById('btnModoAdminHeader').style.display = 'inline-block';
                document.getElementById('rodapeSwitch').style.display = 'none';
                renderizarAdmin();
            } else if(senha !== null) {
                alert('Senha incorreta!');
            }
        }

        function alternarParaAdmin() {
            document.getElementById('painelCliente').style.display = 'none';
            document.getElementById('painelAdmin').style.display = 'block';
            document.getElementById('rodapeSwitch').style.display = 'none';
            renderizarAdmin();
        }

        function voltarModoCliente() {
            document.getElementById('painelAdmin').style.display = 'none';
            document.getElementById('painelCliente').style.display = 'block';
            document.getElementById('rodapeSwitch').style.display = 'block';
        }

        let carros = JSON.parse(localStorage.getItem('carros_william_v9')) || [];

        function renderizarAdmin() {
            const corpo = document.getElementById('listaCarros');
            corpo.innerHTML = '';
            
            let filtro = document.getElementById('filtroTurno').value;
            let faturamentoHoje = 0;
            let totalFilaCount = 0;
            let totalProntosCount = 0;

            carros.forEach((carro, index) => {
                if(carro.status === 'Na Fila' || carro.status === 'Lavando') totalFilaCount++;
                if(carro.status === 'Pronto') totalProntosCount++;
                if(carro.formaPagamento !== 'Fiado') {
                    faturamentoHoje += parseFloat(carro.valorTotal || 0);
                }

                if(filtro !== 'Todos' && carro.turno !== filtro) return;

                let zapClean = carro.whatsapp.replace(/\D/g, '');
                let msgPronto = encodeURIComponent(`Olá ${carro.cliente}! O seu veículo *${carro.modelo}* (${carro.placa}) já está *PRONTO* no *${nomeLavaJato}*! 🚗✨`);
                let linkZapPronto = `https://wa.me/55${zapClean}?text=${msgPronto}`;

                corpo.innerHTML += `<tr>
                    <td><b>${carro.cliente}</b><br><a href="https://wa.me/55${zapClean}" target="_blank" class="btn-zap">💬 WhatsApp</a></td>
                    <td>⏰ ${carro.horario || '--:--'} (${carro.turno})<br>📍 ${carro.localizacao}</td>
                    <td><b>${carro.tipo}</b> - ${carro.placa}<br><small>${carro.modelo}</small><br><i>${carro.servicos.join(', ')}</i></td>
                    <td>💳 ${carro.formaPagamento}<br><b>R$ ${parseFloat(carro.valorTotal || 0).toFixed(2)}</b></td>
                    <td><b>${carro.status}</b></td>
                    <td>
                        ${carro.status === 'Na Fila' ? `<button onclick="atualizar(${index}, 'Lavando')" style="background-color: #007bff; color:white; padding: 4px 8px; border:none; border-radius:3px; font-size:10px; cursor:pointer;">▶ Iniciar</button>` : ''}
                        ${carro.status === 'Lavando' ? `<a href="${linkZapPronto}" target="_blank" onclick="atualizar(${index}, 'Pronto')" style="background-color: #ffc107; color: black; padding: 4px 8px; text-decoration:none; border-radius:3px; font-size:10px; font-weight:bold; display:inline-block;">🔔 Pronto</a>` : ''}
                        ${carro.status === 'Pronto' ? `<button onclick="remover(${index})" style="background-color: #dc3545; color:white; padding: 4px 8px; border:none; border-radius:3px; font-size:10px; cursor:pointer;">✔ Finalizar</button>` : ''}
                        <button onclick="excluirItem(${index})" style="background-color: #333; color:white; padding: 4px 6px; border:none; border-radius:3px; font-size:9px; cursor:pointer; margin-top:2px;">Excluir</button>
                    </td>
                </tr>`;
            });

            document.getElementById('faturamentoHoje').innerText = `R$ ${faturamentoHoje.toFixed(2)}`;
            document.getElementById('totalFila').innerText = totalFilaCount;
            document.getElementById('totalProntos').innerText = totalProntosCount;
        }

        function adicionarCarroAdmin() {
            const cliente = document.getElementById('cliente').value.trim();
            const whatsapp = document.getElementById('whatsapp').value.trim();
            const localizacao = document.getElementById('localizacao').value.trim();
            const horario = document.getElementById('horario').value;
            const turno = document.getElementById('turno').value;
            const tipo = document.getElementById('tipoVeiculo').value;
            const placa = document.getElementById('placa').value.toUpperCase().trim();
            const modelo = document.getElementById('modelo').value.trim();
            const valorTotal = document.getElementById('valorTotal').value || '0';
            const formaPagamento = document.getElementById('formaPagamento').value;
            
            const checkboxes = document.querySelectorAll('input[name="servico"]:checked');
            let servicos = [];
            checkboxes.forEach((cb) => { servicos.push(cb.value); });

            if(!cliente) return alert('Informe o nome!');
            if(!whatsapp) return alert('Informe o WhatsApp!');
            if(!placa) return alert('Informe a placa!');
            if(servicos.length === 0) return alert('Selecione um serviço!');

            carros.push({cliente, whatsapp, localizacao, horario, turno, tipo, placa, modelo, servicos, valorTotal, formaPagamento, status: 'Na Fila'});
            localStorage.setItem('carros_william_v9', JSON.stringify(carros));
            
            document.getElementById('cliente').value = '';
            document.getElementById('whatsapp').value = '';
            document.getElementById('localizacao').value = '';
            document.getElementById('horario').value = '';
            document.getElementById('placa').value = '';
            document.getElementById('modelo').value = '';
            document.getElementById('valorTotal').value = '';
            checkboxes.forEach(cb => cb.checked = false);

            renderizarAdmin();
            alert('Agendamento registrado com sucesso!');
        }

        function atualizar(index, novoStatus) {
            carros[index].status = novoStatus;
            localStorage.setItem('carros_william_v9', JSON.stringify(carros));
            renderizarAdmin();
        }

        function remover(index) {
            if(confirm('Deseja concluir e arquivar este atendimento?')) {
                carros.splice(index, 1);
                localStorage.setItem('carros_william_v9', JSON.stringify(carros));
                renderizarAdmin();
            }
        }

        function excluirItem(index) {
            if(confirm('Tem certeza que deseja apagar este registro?')) {
                carros.splice(index, 1);
                localStorage.setItem('carros_william_v9', JSON.stringify(carros));
                renderizarAdmin();
            }
        }

        function enviarLinkApp() {
            let appUrl = document.getElementById('appLink').value.trim();
            localStorage.setItem('app_link_url', appUrl);
            let tel = prompt('Digite o WhatsApp do cliente para enviar o link (com DDD):');
            if (!tel) return;
            let zapClean = tel.replace(/\D/g, '');
            let msg = encodeURIComponent(`Olá! Aqui é do *${nomeLavaJato}* 🚗✨. Acesse nosso sistema para solicitar seu orçamento e agendamento por este link: ${appUrl}`);
            window.open(`https://wa.me/55${zapClean}?text=${msg}`, '_blank');
        }
    </script>
</body>
</html>

