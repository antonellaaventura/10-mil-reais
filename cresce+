<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CRESCE+ - Plano com R$ 10.000</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary: #2ECC71;
            --secondary: #F39C12;
            --accent: #3498DB;
            --dark: #2C3E50;
            --light: #f8f9fa;
        }
        
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: #f5f8fa;
            color: #333;
            line-height: 1.6;
            padding: 0;
            margin: 0;
        }
        
        .container {
            max-width: 1100px;
            margin: 0 auto;
            padding: 20px;
        }
        
        header {
            background: linear-gradient(135deg, #2ECC71 0%, #27AE60 100%);
            color: white;
            padding: 25px 20px;
            text-align: center;
            border-radius: 0 0 20px 20px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.1);
            margin-bottom: 30px;
        }
        
        .logo {
            display: flex;
            justify-content: center;
            align-items: center;
            margin-bottom: 15px;
            flex-wrap: wrap;
        }
        
        .logo-icon {
            font-size: 36px;
            margin-right: 15px;
            color: #F39C12;
        }
        
        h1 {
            font-size: 2.2rem;
            margin-bottom: 10px;
        }
        
        .subtitle {
            font-size: 1.2rem;
            font-weight: 300;
            margin-bottom: 20px;
        }
        
        .content-box {
            background: white;
            border-radius: 15px;
            padding: 25px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.05);
            margin-bottom: 25px;
        }
        
        h2 {
            color: #2ECC71;
            margin-bottom: 20px;
            text-align: center;
            font-size: 1.8rem;
            position: relative;
            padding-bottom: 10px;
        }
        
        h2:after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 80px;
            height: 4px;
            background: #F39C12;
            border-radius: 2px;
        }
        
        h3 {
            color: #3498DB;
            margin: 20px 0 15px;
            font-size: 1.4rem;
            display: flex;
            align-items: center;
        }
        
        h3 i {
            margin-right: 10px;
        }
        
        .card-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            margin: 25px 0;
        }
        
        .card {
            background: #f8f9fa;
            padding: 20px;
            border-radius: 12px;
            border-left: 5px solid var(--accent);
            transition: transform 0.3s ease;
        }
        
        .card:hover {
            transform: translateY(-5px);
        }
        
        .card i {
            font-size: 2.2rem;
            margin-bottom: 15px;
            color: #3498DB;
            display: block;
            text-align: center;
        }
        
        .highlight {
            background-color: #FFF8E1;
            padding: 20px;
            border-radius: 10px;
            border-left: 5px solid var(--secondary);
            margin: 20px 0;
        }
        
        .steps {
            counter-reset: step;
            margin: 25px 0;
        }
        
        .step {
            margin-bottom: 25px;
            padding-left: 70px;
            position: relative;
        }
        
        .step:before {
            counter-increment: step;
            content: counter(step);
            position: absolute;
            left: 0;
            top: 0;
            width: 50px;
            height: 50px;
            background: var(--primary);
            color: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5em;
            font-weight: bold;
        }
        
        table {
            width: 100%;
            border-collapse: collapse;
            margin: 20px 0;
            box-shadow: 0 0 15px rgba(0,0,0,0.05);
        }
        
        th, td {
            padding: 12px 15px;
            text-align: left;
            border-bottom: 1px solid #ddd;
        }
        
        th {
            background-color: #2ECC71;
            color: white;
            font-weight: 500;
        }
        
        tr:nth-child(even) {
            background-color: #f8f9fa;
        }
        
        .strategy-box {
            background: linear-gradient(135deg, #E8F5E9 0%, #E3F2FD 100%);
            padding: 25px;
            border-radius: 12px;
            margin: 25px 0;
        }
        
        .conclusion {
            background: linear-gradient(135deg, var(--primary) 0%, var(--accent) 100%);
            color: white;
            padding: 30px;
            border-radius: 12px;
            text-align: center;
            margin-top: 30px;
        }
        
        .btn {
            display: inline-block;
            background: #F39C12;
            color: white;
            padding: 12px 30px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            margin: 15px 10px;
            transition: all 0.3s ease;
        }
        
        .btn:hover {
            background: #E67E22;
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }
        
        .checklist {
            margin: 20px 0;
        }
        
        .checklist-item {
            display: flex;
            align-items: flex-start;
            margin-bottom: 15px;
        }
        
        .checklist-icon {
            color: #2ECC71;
            margin-right: 15px;
            font-size: 1.2rem;
            margin-top: 3px;
        }
        
        .loan-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 15px;
            margin: 20px 0;
        }
        
        .loan-card {
            background: white;
            padding: 15px;
            border-radius: 10px;
            text-align: center;
            box-shadow: 0 3px 10px rgba(0,0,0,0.08);
            border: 1px solid #eee;
        }
        
        .loan-value {
            font-size: 1.4rem;
            font-weight: bold;
            color: var(--primary);
            margin: 10px 0;
        }
        
        .progress-container {
            width: 100%;
            background-color: #e0e0e0;
            border-radius: 10px;
            margin: 15px 0;
        }
        
        .progress-bar {
            height: 20px;
            border-radius: 10px;
            background: linear-gradient(90deg, #2ECC71 0%, #3498DB 100%);
            text-align: center;
            line-height: 20px;
            color: white;
            font-weight: bold;
        }
        
        @media (max-width: 768px) {
            .container {
                padding: 15px;
            }
            
            h1 {
                font-size: 1.8rem;
            }
            
            h2 {
                font-size: 1.5rem;
            }
            
            .content-box {
                padding: 20px;
            }
            
            .card-container {
                grid-template-columns: 1fr;
            }
            
            .step {
                padding-left: 60px;
            }
            
            .step:before {
                width: 40px;
                height: 40px;
                font-size: 1.2rem;
            }
            
            .loan-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <header>
        <div class="logo">
            <i class="fas fa-seedling logo-icon"></i>
            <h1>CRESCE+ com R$ 10.000</h1>
        </div>
        <p class="subtitle">Estratégia para empréstimos a partir de R$ 500</p>
    </header>

    <div class="container">
        <div class="content-box">
            <h2>Alocação Estratégica do Capital de R$ 10.000</h2>
            
            <div class="highlight">
                <h4>💡 Vantagem do Capital de R$ 10.000:</h4>
                <p>Com R$ 10.000, você já pode operar com uma estrutura mais robusta, oferecer empréstimos a partir de R$ 500 e estabelecer processos mais profissionais desde o início.</p>
            </div>
            
            <h3><i class="fas fa-chart-pie"></i> Distribuição do Capital</h3>
            
            <div class="progress-container">
                <div class="progress-bar" style="width: 70%">70% - Capital para Empréstimos</div>
            </div>
            
            <div class="progress-container">
                <div class="progress-bar" style="width: 20%">20% - Estrutura Operacional</div>
            </div>
            
            <div class="progress-container">
                <div class="progress-bar" style="width: 10%">10% - Assessoria Jurídica</div>
            </div>
            
            <div class="loan-grid">
                <div class="loan-card">
                    <i class="fas fa-hand-holding-usd" style="color: #2ECC71; font-size: 2rem;"></i>
                    <h4>Capital para Empréstimos</h4>
                    <div class="loan-value">R$ 7.000</div>
                    <p>(70% do total)</p>
                </div>
                
                <div class="loan-card">
                    <i class="fas fa-tools" style="color: #3498DB; font-size: 2rem;"></i>
                    <h4>Estrutura Operacional</h4>
                    <div class="loan-value">R$ 2.000</div>
                    <p>(20% do total)</p>
                </div>
                
                <div class="loan-card">
                    <i class="fas fa-file-contract" style="color: #F39C12; font-size: 2rem;"></i>
                    <h4>Assessoria Jurídica</h4>
                    <div class="loan-value">R$ 1.000</div>
                    <p>(10% do total)</p>
                </div>
            </div>
            
            <h3><i class="fas fa-money-bill-wave"></i> Estratégia de Empréstimos a partir de R$ 500</h3>
            
            <table>
                <thead>
                    <tr>
                        <th>Valor do Empréstimo</th>
                        <th>Quantidade</th>
                        <th>Público-Alvo</th>
                        <th>Taxa (30 dias)</th>
                        <th>Retorno Esperado</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td>R$ 500</td>
                        <td>8 empréstimos</td>
                        <td>Microempreendedores iniciantes</td>
                        <td>20%</td>
                        <td>R$ 4.800</td>
                    </tr>
                    <tr>
                        <td>R$ 1.000</td>
                        <td>2 empréstimos</td>
                        <td>Pequenos negócios consolidados</td>
                        <td>25%</td>
                        <td>R$ 2.500</td>
                    </tr>
                    <tr>
                        <td>R$ 1.500</td>
                        <td>1 empréstimo</td>
                        <td>Negócios em expansão</td>
                        <td>30%</td>
                        <td>R$ 1.950</td>
                    </tr>
                    <tr>
                        <td><strong>Total</strong></td>
                        <td><strong>11 empréstimos</strong></td>
                        <td><strong>-</strong></td>
                        <td><strong>-</strong></td>
                        <td><strong>R$ 9.250</strong></td>
                    </tr>
                </tbody>
            </table>
            
            <div class="highlight">
                <h4>📊 Projeção Realista:</h4>
                <p>Considerando uma taxa de inadimplência de 12%, o retorno esperado seria de aproximadamente <strong>R$ 8.140</strong>, representando um ganho de <strong>R$ 1.140</strong> sobre o capital de R$ 7.000 em 30-60 dias.</p>
            </div>
        </div>
        
        <div class="content-box">
            <h2>Estrutura Jurídica com R$ 1.000</h2>
            
            <div class="strategy-box">
                <h3><i class="fas fa-balance-scale"></i> Estratégia Jurídica Avançada</h3>
                <p>Com R$ 1.000 para assessoria jurídica, você pode estruturar melhor seu negócio:</p>
                
                <div class="card-container">
                    <div class="card">
                        <i class="fas fa-building"></i>
                        <h4>Constituição como ME</h4>
                        <p>Registro como Microempresa (ME) com capital social de R$ 10.000.</p>
                    </div>
                    
                    <div class="card">
                        <i class="fas fa-handshake"></i>
                        <h4>Contrato de Correspondência</h4>
                        <p>Formalização como correspondente bancário de uma instituição financeira.</p>
                    </div>
                    
                    <div class="card">
                        <i class="fas fa-file-contract"></i>
                        <h4>Contratos Personalizados</h4>
                        <p>Desenvolvimento de contratos específicos para empréstimos a partir de R$ 500.</p>
                    </div>
                </div>
            </div>
            
            <h3><i class="fas fa-clipboard-list"></i> Detalhamento dos Custos Jurídicos</h3>
            
            <table>
                <thead>
                    <tr>
                        <th>Item</th>
                        <th>Descrição</th>
                        <th>Custo Estimado</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td>Constituição como ME</td>
                        <td>Registro formal como Microempresa</td>
                        <td>R$ 300-500</td>
                    </tr>
                    <tr>
                        <td>Contrato de Correspondente</td>
                        <td>Formalização de parceria com instituição financeira</td>
                        <td>R$ 200-300</td>
                    </tr>
                    <tr>
                        <td>Contratos Personalizados</td>
                        <td>Desenvolvimento de minutas específicas</td>
                        <td>R$ 200-400</td>
                    </tr>
                    <tr>
                        <td>Termos e Políticas</td>
                        <td>Termos de uso e política de privacidade</td>
                        <td>R$ 100-200</td>
                    </tr>
                    <tr>
                        <td><strong>Total</strong></td>
                        <td><strong></strong></td>
                        <td><strong>R$ 800-1.400</strong></td>
                    </tr>
                </tbody>
            </table>
            
            <div class="highlight">
                <h4>⚖️ Vantagem da ME:</h4>
                <p>Como Microempresa, você pode faturar até R$ 360.000 por ano, tem regime tributário simplificado e maior credibilidade perante clientes e parceiros.</p>
            </div>
        </div>
        
        <div class="content-box">
            <h2>Estrutura Operacional com R$ 2.000</h2>
            
            <h3><i class="fas fa-laptop-code"></i> Infraestrutura Tecnológica Profissional</h3>
            <p>Com R$ 2.000, você pode implementar uma estrutura mais robusta:</p>
            
            <div class="loan-grid">
                <div class="loan-card">
                    <i class="fas fa-mobile-alt" style="color: #3498DB;"></i>
                    <h4>WhatsApp Business API</h4>
                    <p>Comunicação profissional com clientes</p>
                    <div class="loan-value">R$ 100/mês</div>
                </div>
                
                <div class="loan-card">
                    <i class="fas fa-cloud" style="color: #2ECC71;"></i>
                    <h4>Sistema de Gestão</h4>
                    <p>Plataforma básica para controle de empréstimos</p>
                    <div class="loan-value">R$ 200/mês</div>
                </div>
                
                <div class="loan-card">
                    <i class="fas fa-shield-alt" style="color: #F39C12;"></i>
                    <h4>Certificado SSL</h4>
                    <p>Segurança para dados dos clientes</p>
                    <div class="loan-value">R$ 100/ano</div>
                </div>
                
                <div class="loan-card">
                    <i class="fas fa-server" style="color: #E74C3C;"></i>
                    <h4>Hospedagem Profissional</h4>
                    <p>Site e sistemas com melhor performance</p>
                    <div class="loan-value">R$ 100/mês</div>
                </div>
            </div>
            
            <h3><i class="fas fa-tasks"></i> Processos Operacionais para Empréstimos Maiores</h3>
            <div class="checklist">
                <div class="checklist-item">
                    <i class="fas fa-check-circle checklist-icon"></i>
                    <div>
                        <strong>Análise de crédito simplificada</strong> - Checklist para avaliação de solicitantes
                    </div>
                </div>
                
                <div class="checklist-item">
                    <i class="fas fa-check-circle checklist-icon"></i>
                    <div>
                        <strong>Contratação digital</strong> - Assinatura eletrônica de contratos
                    </div>
                </div>
                
                <div class="checklist-item">
                    <i class="fas fa-check-circle checklist-icon"></i>
                    <div>
                        <strong>Pagamento via PIX</strong> - Utilizando chave PIX do CNPJ
                    </div>
                </div>
                
                <div class="checklist-item">
                    <i class="fas fa-check-circle checklist-icon"></i>
                    <div>
                        <strong>Cobrança automatizada</strong> - Lembretes de vencimento via WhatsApp
                    </div>
                </div>
                
                <div class="checklist-item">
                    <i class="fas fa-check-circle checklist-icon"></i>
                    <div>
                        <strong>Relatórios de performance</strong> - Acompanhamento de indicadores-chave
                    </div>
                </div>
            </div>
        </div>
        
        <div class="content-box">
            <h2>Roadmap de Implementação em 60 Dias</h2>
            
            <div class="steps">
                <div class="step">
                    <h3>Semana 1: Estruturação Jurídica</h3>
                    <p>Constituição como ME, formalização como correspondente bancário, desenvolvimento de contratos.</p>
                </div>
                
                <div class="step">
                    <h3>Semana 2: Infraestrutura Tecnológica</h3>
                    <p>Implementação do sistema de gestão, configuração do WhatsApp Business, criação de processos.</p>
                </div>
                
                <div class="step">
                    <h3>Semana 3-4: Captação de Clientes</h3>
                    <p>Seleção de 5-7 clientes iniciais para empréstimos entre R$ 500 e R$ 1.500.</p>
                </div>
                
                <div class="step">
                    <h3>Mês 2: Operação e Ajustes</h3>
                    <p>Monitoramento dos primeiros empréstimos, ajustes nos processos, expansão da carteira.</p>
                </div>
            </div>
            
            <div class="highlight">
                <h4>🎯 Metas Realistas com R$ 10.000:</h4>
                <ul>
                    <li>11-15 empréstimos no primeiro mês</li>
                    <li>Retorno de 15-20% sobre o capital emprestado</li>
                    <li>Taxa de inadimplência abaixo de 12%</li>
                    <li>Processos validados para escala</li>
                </ul>
            </div>
        </div>
        
        <div class="conclusion">
            <h2>Vantagens da Estratégia com R$ 10.000</h2>
            <p>Com R$ 10.000, você pode implementar o CRESCE+ com várias vantagens em relação ao modelo com R$ 5.000:</p>
            
            <div class="checklist" style="text-align: left; max-width: 650px; margin: 20px auto;">
                <div class="checklist-item">
                    <i class="fas fa-check-circle checklist-icon"></i>
                    <div>Maior <strong>credibilidade</strong> com clientes (empréstimos a partir de R$ 500)</div>
                </div>
                
                <div class="checklist-item">
                    <i class="fas fa-check-circle checklist-icon"></i>
                    <div>Estrutura jurídica mais <strong>robusta</strong> (Microempresa instead of MEI)</div>
                </div>
                
                <div class="checklist-item">
                    <i class="fas fa-check-circle checklist-icon"></i>
                    <div>Melhor <strong>tecnologia</strong> para gestão e atendimento</div>
                </div>
                
                <div class="checklist-item">
                    <i class="fas fa-check-circle checklist-icon"></i>
                    <div>Processos mais <strong>profissionais</strong> desde o início</div>
                </div>
                
                <div class="checklist-item">
                    <i class="fas fa-check-circle checklist-icon"></i>
                    <div>Capacidade de <strong>atrair parceiros</strong> estratégicos</div>
                </div>
                
                <div class="checklist-item">
                    <i class="fas fa-check-circle checklist-icon"></i>
                    <div>Preparação para <strong>crescimento acelerado</strong> após validação</div>
                </div>
            </div>
            
            <p>Esta estratégia posiciona o CRESCE+ como uma operação mais profissional desde o início, facilitando a captação de investimentos futuros.</p>
            
            <a href="#start" class="btn">Iniciar Implementação</a>
        </div>
    </div>

    <script>
        // Script para interações básicas
        document.addEventListener('DOMContentLoaded', function() {
            // Animação das barras de progresso
            const progressBars = document.querySelectorAll('.progress-bar');
            progressBars.forEach(bar => {
                const width = bar.style.width;
                bar.style.width = '0';
                setTimeout(() => {
                    bar.style.transition = 'width 1.5s ease-in-out';
                    bar.style.width = width;
                }, 500);
            });
            
            // Destacar cards ao passar o mouse
            const cards = document.querySelectorAll('.card');
            cards.forEach(card => {
                card.addEventListener('mouseenter', () => {
                    card.style.transform = 'translateY(-5px)';
                    card.style.boxShadow = '0 10px 20px rgba(0,0,0,0.1)';
                });
                
                card.addEventListener('mouseleave', () => {
                    card.style.transform = 'translateY(0)';
                    card.style.boxShadow = '0 4px 10px rgba(0,0,0,0.05)';
                });
            });
        });
    </script>
</body>
</html>
