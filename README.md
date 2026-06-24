

flashcards = []  
usuarios = []    
usuario_logado = None  
def cadastrar_usuario():
    
    print("\n--- CADASTRO DE USUÁRIO ---")
    nome = input("Digite seu nome: ")
    email = input("Digite seu email: ")
    senha = input("Digite sua senha: ")

    for u in usuarios:
        if u["email"] == email:
            print(" Email já cadastrado!")
            return
    usuarios.append({"nome": nome, "email": email, "senha": senha})
    print(f"Usuário '{nome}' cadastrado com sucesso!")

def fazer_login():
    
    global usuario_logado
    print("\n--- LOGIN ---")
    email = input("Email: ")
    senha = input("Senha: ")

    for u in usuarios:
        if u["email"] == email and u["senha"] == senha:
            usuario_logado = u
            print(f" Bem-vindo(a), {u['nome']}!")
            return

    print(" Email ou senha incorretos.")

def criar_flashcard():
    
    if not usuario_logado:
        print("  Você precisa estar logado!")
        return

    print("\n--- CRIAR FLASHCARD ---")
    pergunta = input("Pergunta: ")
    resposta = input("Resposta: ")
    categoria = input("Categoria (ex: inglês, história): ")
    flashcards.append({
        "id": len(flashcards) + 1,
        "pergunta": pergunta,
        "resposta": resposta,
        "categoria": categoria,
        "dono": usuario_logado["nome"]
    })
    print(" Flashcard criado com sucessores!")
def editar_flashcard():
    
    if not usuario_logado:
        print("  Você precisa estar logado!")
        return

    listar_flashcards()
    if not flashcards:
        return

    try:
        id_card = int(input("\nDigite o ID do flashcard para editar: "))
        for card in flashcards:
            if card["id"] == id_card:
                print(f"Editando: '{card['pergunta']}'")
                card["pergunta"] = input("Nova pergunta: ")
                card["resposta"] = input("Nova resposta: ")
                print("Flashcard editado!")
                return
        print(" Flashcard não encontrado.")
    except ValueError:
        print("ID inválido.")

def excluir_flashcard():
    
    if not usuario_logado:
        print("  Você precisa estar logado!")
        return

    listar_flashcards()
    if not flashcards:
        return

    try:
        id_card = int(input("\nDigite o ID do flashcard para excluir: "))
        for card in flashcards:
            if card["id"] == id_card:
                flashcards.remove(card)
                print("Flashcard excluído!")
                return
        print(" Flashcard não encontrada.")
    except ValueError:
        print(" ID inválido.")
def listar_flashcards():
    
    print("\n--- SEUS FLASHCARDS ---")
    if not flashcards:
        print("Nenhum flashcard cadstrado ainda.")
        return

    categorias = {}
    for card in flashcards:
        cat = card["categoria"]
        if cat not in categorias:
            categorias[cat] = []
        categorias[cat].append(card)

    for cat, cards in categorias.items():
        print(f"\n Categoria: {cat.upper()}")
        for card in cards:
            print(f"  [ID {card['id']}] Pergunta: {card['pergunta']}")
def modo_estudo():
    
    if not usuario_logado:
        print("Você precisa estar logado!")
        return

    if not flashcards:
        print("Nenhum flashcard para estudar!")
        return

    print("\n-- MODO DE ESTUDO ---")
    print("Responda cada pergunta e veja se acertou!\n")

    acertos = 0
    for card in flashcards:
        print(f"Pergunta: {card['pergunta']}")
        input("Pressione ENTER para ver a resposta...")
        print(f" Resposta: {card['resposta']}")
        avaliacao = input("Você acertou? (s/n): ").lower()
        if avaliacao == "s":
            acertos += 1
        print("-" * 30)

    total = len(flashcards)
    print(f"\n Resultado: {acertos}/{total} acertos ({int(acertos/total*100)}%)")
def pesquisar_flashcard():
    
    print("\n--- PESQUISAR FLASHCARD ---")
    termo = input("Digite o termo de busca: ").lower()
    encontrados = [c for c in flashcards if termo in c["pergunta"].lower() or termo in c["categoria"].lower()]

    if encontrados:
        for card in encontrados:
            print(f"[ID {card['id']}] [{card['categoria']}] {card['pergunta']}")
    else:
        print("Nenhum flashcard encontrado.")
def menu():
    while True:
        print("\n" + "="*45)
        print("  PROJETO MEMÓRIA - Flashcards")
        print("="*45)
        if usuario_logado:
            print(f" Logado como: {usuario_logado['nome']}")
        print("""
  1 Cadastrar usuário
  2. Fazer login
  3. Criar flashcard
  4. Editar flashcard
  5. Excluir flashcard
  6. Ver todos os flashcards
  7. Modo de estudo
  8 Pesquisar flashcard
  0. Sair
        """)
        opcao = input("Escolha uma opção: ")
        if opcao == "1":
            cadastrar_usuario()
        elif opcao == "2":
            fazer_login()
        elif opcao == "3":
            criar_flashcard()
        elif opcao == "4":
            editar_flashcard()
        elif opcao == "5":
            excluir_flashcard()
        elif opcao == "6":
            listar_flashcards()
        elif opcao == "7":
            modo_estudo()
        elif opcao == "8":
            pesquisar_flashcard()
        elif opcao == "0":
            print("\nAté logo! Bons estudos!")
            break
        else:
            print(" Opção inválida.")

if __name__ == "__main__":
    menu()
