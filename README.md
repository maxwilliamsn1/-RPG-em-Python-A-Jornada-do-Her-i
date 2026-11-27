
import random
# CRIAÇAO E CONFIGURAÇAO
def criar_personagem():
    print("--- CRIAÇÃO DE PERSONAGEM ---")
    nome = input("Digite o nome do seu herói: ")
    
    print("Escolha sua classe:\n1. Guerreiro (Mais HP)\n2. Mago (Mais Ataque)\n3. Arqueiro (Equilibrado)")
    classe_escolhida = input("Opção: ")
    
    if classe_escolhida == "1":
        classe, hp, atk, dfs = "Guerreiro", 120, 15, 10
    elif classe_escolhida == "2":
        classe, hp, atk, dfs = "Mago", 80, 25, 5
    else:
        classe, hp, atk, dfs = "Arqueiro", 100, 18, 8
     # RETORNO DO DICIONÁRIO COMPLETO DO PERSONAGEM
    return {
        "nome": nome, "classe": classe, "nivel": 1, "exp": 0,
        "hp_max": hp, "hp_atual": hp, "ataque": atk, "defesa": dfs,
        "inventario": ["Poção de Cura", "Poção de Cura", "Espada Amolada"]
    }

def gerar_inimigos():
# RETORNA UMA LISTA COM OS DICIONÁRIOS DOS 5 INIMIGOS DO JOGO
    return [
        {"nome": "Goblin", "hp_max": 40, "hp_atual": 40, "ataque": 12, "defesa": 3, "exp_dada": 50},
        {"nome": "Lobo Selvagem", "hp_max": 50, "hp_atual": 50, "ataque": 14, "defesa": 4, "exp_dada": 60},
        {"nome": "Orc Guerreiro", "hp_max": 70, "hp_atual": 70, "ataque": 18, "defesa": 6, "exp_dada": 80},
        {"nome": "Feiticeiro Sombrio", "hp_max": 60, "hp_atual": 60, "ataque": 22, "defesa": 2, "exp_dada": 90},
        {"nome": "DRAGÃO (CHEFÃO)", "hp_max": 150, "hp_atual": 150, "ataque": 28, "defesa": 12, "exp_dada": 0}
    ]
# FUNÇOES DE COMBATE E AÇOES
def calcular_ataque(atacante, defensor):
    # AQUI CALCULAMOS O DANO CAUSADO PELO ATACANTE E RECEBIDO PELO DEFENSOR
    # O RANDOM FOI UTILIZADO PARA DEFINIR UMA VARIAÇAO DE DANO NO ATAQUE
    variacao = random.randint(-3, 3)
    dano = (atacante["ataque"] + variacao) - defensor["defesa"]
    
    if dano < 5: 
        dano = 5 # ISSO DEFINE UM DANO MÍNIMO PARA A BATALHA NÃO TRAVAR
        
    defensor["hp_atual"] -= dano
    print(f"⚔️ {atacante['nome']} atacou {defensor['nome']} e causou {dano} de dano!")

def usar_item(personagem):
    if not personagem["inventario"]:
        print(" Seu inventário está vazio!")
        return False  # O RETURN FALSE INDICA QUE NENHUM ITEM FOI USADO E NÃO HOUVE PERDA DE TURNO
        
    print("\n--- INVENTÁRIO ---")
    for i, item in enumerate(personagem["inventario"]):
        print(f"{i + 1}. {item}")
    print("0. Voltar")
    
    escolha = int(input("Escolha o item: ")) - 1
    
    if escolha == -1:
        return False
        
    if 0 <= escolha < len(personagem["inventario"]):
        item_usado = personagem["inventario"].pop(escolha) # O POP REMOVE O ITEM DA LISTA
        
        if item_usado == "Poção de Cura":
            personagem["hp_atual"] = min(personagem["hp_max"], personagem["hp_atual"] + 40)
            print(f" Você usou {item_usado} e recuperou vida! HP atual: {personagem['hp_atual']}/{personagem['hp_max']}")
        elif item_usado == "Espada Amolada":
            personagem["ataque"] += 5
            print(f" Você usou {item_usado}! Seu ataque aumentou permanentemente em 5.")
        return True
    return False

def verificar_evolucao(p, exp_ganha):
    p["exp"] += exp_ganha
    print(f" Você ganhou {exp_ganha} de EXP!")
    if p["exp"] >= 100:
        p["nivel"] += 1
        p["exp"] -= 100
        p["hp_max"] += 20
        p["hp_atual"] = p["hp_max"] 
        p["ataque"] += 4
        print(f" SUBIU DE NÍVEL! Agora você está no Nível {p['nivel']}!")
# FLUXO PRINCIPAL DO JOGO

jogador = criar_personagem()
inimigos = gerar_inimigos()

print(f"\nPartiu jornada, {jogador['nome']} o {jogador['classe']}!")
# AQUI NÓS CRIAMOS O LOOP PARA ENFRENTAR A LISTA DE INIMIGOS

for inimigo in inimigos:
    print(f"\n UM {inimigo['nome']} SELVAGEM APARECEU!")

    while jogador["hp_atual"] > 0 and inimigo["hp_atual"] > 0:
        print(f"\n{jogador['nome']}: {jogador['hp_atual']}/{jogador['hp_max']} HP | {inimigo['nome']}: {inimigo['hp_atual']}/{inimigo['hp_max']} HP")
        print("1. Atacar\n2. Usar Item")
        acao = input("Escolha sua ação: ")
        
        turno_valido = True
        if acao == "1":
            calcular_ataque(jogador, inimigo)
        elif acao == "2":
            turno_valido = usar_item(jogador) # SÓ GASTA O TURNO SE O JOGADOR REALMENTE USAR O ITEM
        else:
            print("Ação inválida!")
            turno_valido = False
            # TURNO DO INIMIGO (SE ELE AINDA ESTIVER VIVO)
        if inimigo["hp_atual"] > 0 and turno_valido:
            calcular_ataque(inimigo, jogador)
         # AQUI OCORRE A VERIFICAÇAO DE QUEM VENCEU A BATALHA   
    if jogador["hp_atual"] <= 0:
        print("\n Você foi derrotado... GAME OVER!")
        break
    else:
        print(f" Você derrotou o {inimigo['nome']}!")
        if inimigo["nome"] != "DRAGÃO (CHEFÃO)":
            verificar_evolucao(jogador, inimigo["exp_dada"])
            # RECOMPENSA DA BATALHA PARA MANTER O INVENTÁRIO CHEIO
            jogador["inventario"].append("Poção de Cura") 
        else:
            print("\n PARABÉNS! Você derrotou o Dragão e salvou o reino! FIM DE JOGO!")
