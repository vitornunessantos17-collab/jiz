print("=== BEM-VINDO AO CLUBE DE LEITURA ===")

# 1. Entrada de dados do cliente (baseado na Aula 2)
nome_cliente = input("Digite o nome do leitor: ")
qtd_ficcao = int(input("Quantos livros de Ficção (10 pts cada) você leu? "))
qtd_n_ficcao = int(input("Quantos livros de Não-Ficção (8 pts cada) você leu? "))
qtd_infantil = int(input("Quantos livros Infantis (6 pts cada) você leu? "))

# 2. Cálculo da pontuação (baseado na Aula 1)
pontos_totais = (qtd_ficcao * 10) + (qtd_n_ficcao * 8) + (qtd_infantil * 6)

# 3. Cálculo de recompensas usando divisão inteira // (baseado na Aula 2)
# A cada 20 pontos, o leitor ganha 1 marcador de página exclusivo
marcadores_ganhos = pontos_totais // 20
pontos_restantes = pontos_totais % 20  # O símbolo % pega o que sobrou da divisão

# 4. Exibição do relatório final
print("\n--- RESUMO DO LEITOR ---")
print(f"Leitor: {nome_cliente}")
print(f"Pontuação total: {pontos_totais} pontos")
print(f"Brindes conquistados: {marcadores_ganhos} marcador(es) de página")
print(f"Pontos acumulados para o próximo brinde: {pontos_restantes} pontos")
Use o código com cuidado.


                        
