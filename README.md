<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nexus - Controle de Rotinas Avançado</title>
    <!-- Tailwind CSS para design moderno -->
    <script src="https://jsdelivr.net"></script>
    <!-- Lucide Icons para os ícones -->
    <script src="https://unpkg.com"></script>
</head>
<body class="bg-slate-50 text-slate-800 font-sans antialiased">

    <div class="flex h-screen overflow-hidden">
        <!-- Barra Lateral -->
        <aside class="w-64 bg-slate-900 text-white flex flex-col justify-between hidden md:flex shrink-0">
            <div>
                <div class="p-6 flex items-center gap-3 border-b border-slate-800">
                    <i data-lucide="layers" class="text-indigo-400 w-8 h-8"></i>
                    <span class="text-xl font-bold tracking-wider">NEXUS</span>
                </div>
                <nav class="p-4 space-y-2">
                    <a href="#" class="flex items-center gap-3 p-3 bg-indigo-600 text-white rounded-lg font-medium">
                        <i data-lucide="layout-dashboard" class="w-5 h-5"></i> Dashboard
                    </a>
                </nav>
            </div>
            <div class="p-4 border-t border-slate-800 text-xs text-slate-500 text-center">
                Nexus LocalDB v1.1
            </div>
        </aside>

        <!-- Área Principal -->
        <main class="flex-1 flex flex-col overflow-y-auto">
            <header class="bg-white border-b border-slate-200 px-8 py-4 flex justify-between items-center shrink-0">
                <div>
                    <h1 class="text-2xl font-bold text-slate-900">Painel Administrativo</h1>
                    <p class="text-sm text-slate-500">Controle avançado de prazos, responsáveis e persistência de dados.</p>
                </div>
            </header>

            <div class="p-8 space-y-8 flex-1">
                <!-- Cards de KPIs -->
                <section class="grid grid-cols-1 md:grid-cols-3 gap-6">
                    <div class="bg-white p-6 rounded-xl border border-slate-200 shadow-sm flex items-center justify-between">
                        <div>
                            <p class="text-sm font-medium text-slate-500 uppercase tracking-wider">Total de Rotinas</p>
                            <p id="kpi-total" class="text-3xl font-bold text-slate-900 mt-1">0</p>
                        </div>
                        <div class="p-3 bg-indigo-50 text-indigo-600 rounded-lg"><i data-lucide="list-todo" class="w-6 h-6"></i></div>
                    </div>
                    <div class="bg-white p-6 rounded-xl border border-slate-200 shadow-sm flex items-center justify-between">
                        <div>
                            <p class="text-sm font-medium text-slate-500 uppercase tracking-wider">Pendentes</p>
                            <p id="kpi-pendentes" class="text-3xl font-bold text-amber-600 mt-1">0</p>
                        </div>
                        <div class="p-3 bg-amber-50 text-amber-600 rounded-lg"><i data-lucide="clock" class="w-6 h-6"></i></div>
                    </div>
                    <div class="bg-white p-6 rounded-xl border border-slate-200 shadow-sm flex items-center justify-between">
                        <div>
                            <p class="text-sm font-medium text-slate-500 uppercase tracking-wider">Concluídas</p>
                            <p id="kpi-concluidas" class="text-3xl font-bold text-emerald-600 mt-1">0</p>
                        </div>
                        <div class="p-3 bg-emerald-50 text-emerald-600 rounded-lg"><i data-lucide="check-circle" class="w-6 h-6"></i></div>
                    </div>
                </section>

                <!-- Formulário e Tabela -->
                <section class="grid grid-cols-1 lg:grid-cols-3 gap-8 items-start">
                    <!-- Formulário -->
                    <div class="bg-white p-6 rounded-xl border border-slate-200 shadow-sm space-y-4">
                        <h2 class="text-lg font-bold text-slate-900 flex items-center gap-2">
                            <i data-lucide="plus-circle" class="text-indigo-600 w-5 h-5"></i> Nova Rotina
                        </h2>
                        <form id="form-rotina" class="space-y-4">
                            <div>
                                <label class="block text-xs font-semibold text-slate-600 uppercase mb-1">Nome da Atividade</label>
                                <input type="text" id="nome-atividade" required placeholder="Ex: Fechamento de Folha" class="w-full px-3 py-2 border border-slate-200 rounded-lg focus:outline-none focus:border-indigo-500 text-sm">
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-slate-600 uppercase mb-1">Colaborador Responsável</label>
                                <input type="text" id="responsavel-atividade" required placeholder="Ex: Mariana Silva" class="w-full px-3 py-2 border border-slate-200 rounded-lg focus:outline-none focus:border-indigo-500 text-sm">
                            </div>
                            <div class="grid grid-cols-2 gap-4">
                                <div>
                                    <label class="block text-xs font-semibold text-slate-600 uppercase mb-1">Setor</label>
                                    <select id="setor-atividade" class="w-full px-3 py-2 border border-slate-200 rounded-lg focus:outline-none focus:border-indigo-500 text-sm">
                                        <option value="Financeiro">Financeiro</option>
                                        <option value="RH">RH</option>
                                        <option value="Compras">Compras</option>
                                        <option value="Diretoria">Diretoria</option>
                                    </select>
                                </div>
                                <div>
                                    <label class="block text-xs font-semibold text-slate-600 uppercase mb-1">Frequência</label>
                                    <select id="periodo-atividade" class="w-full px-3 py-2 border border-slate-200 rounded-lg focus:outline-none focus:border-indigo-500 text-sm">
                                        <option value="Diária">Diária</option>
                                        <option value="Semanal">Semanal</option>
                                        <option value="Mensal">Mensal</option>
                                    </select>
                                </div>
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-slate-600 uppercase mb-1">Data de Vencimento</label>
                                <input type="date" id="data-atividade" required class="w-full px-3 py-2 border border-slate-200 rounded-lg focus:outline-none focus:border-indigo-500 text-sm">
                            </div>
                            <button type="submit" class="w-full bg-indigo-600 hover:bg-indigo-700 text-white font-medium py-2 rounded-lg text-sm cursor-pointer shadow-sm shadow-indigo-100 transition">
                                Agendar no Nexus
                            </button>
                        </form>
                    </div>

                    <!-- Tabela -->
                    <div class="lg:col-span-2 bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
                        <div class="p-6 border-b border-slate-100 flex justify-between items-center">
                            <h2 class="text-lg font-bold text-slate-900">Monitoramento Operacional</h2>
                            <span class="px-2.5 py-0.5 text-xs font-medium bg-emerald-50 text-emerald-700 rounded-full flex items-center gap-1">
                                <span class="w-1.5 h-1.5 rounded-full bg-emerald-500 animate-pulse"></span> Banco Local Ativo
                            </span>
                        </div>
                        <div class="overflow-x-auto">
                            <table class="w-full text-left border-collapse">
                                <thead>
                                    <tr class="bg-slate-50 border-b border-slate-100 text-xs font-semibold text-slate-500 uppercase tracking-wider">
                                        <th class="p-4">Atividade</th>
                                        <th class="p-4">Responsável</th>
                                        <th class="p-4">Prazo Limite</th>
                                        <th class="p-4">Setor / Frequência</th>
                                        <th class="p-4">Status</th>
                                        <th class="p-4 text-center">Ações</th>
                                    </tr>
                                </thead>
                                <tbody id="lista-rotinas" class="divide-y divide-slate-100 text-sm">
                                    <!-- Inserido dinamicamente via JS -->
                                </tbody>
                            </table>
                        </div>
                    </div>
                </section>
            </div>
        </main>
    </div>

    <script>
        // Carrega dados existentes do LocalStorage ou inicia um array vazio se for o primeiro acesso
        let rotinas = JSON.parse(localStorage.getItem('nexus_rotinas')) || [
            { id: 1, nome: "Auditoria de Notas Fiscais", responsavel: "Mariana Silva", data: "2026-07-20", setor: "Financeiro", periodo: "Mensal", concluida: false },
# nexus-controle
