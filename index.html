<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Registro de Gastos</title>
    <style>
        /* Reset básico */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
            background-color: #f7f8fa;
            margin: 0;
            padding: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }

        .form-container {
            background: #ffffff;
            border-radius: 12px;
            box-shadow: 0 2px 6px rgba(0, 0, 0, 0.1);
            padding: 20px;
            width: 90%;
            max-width: 400px;
            box-sizing: border-box;
        }

        .form-container h2 {
            text-align: center;
            color: #333333;
            font-size: 20px;
            margin-bottom: 20px;
        }

        .form-group {
            margin-bottom: 15px;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            font-size: 14px;
            color: #555555;
        }

        .form-group input,
        .form-group select {
            width: 100%;
            padding: 12px;
            border: 1px solid #e0e0e0;
            border-radius: 8px;
            font-size: 16px;
            background-color: #f9f9f9;
            outline: none;
            transition: border-color 0.2s;
        }

        .form-group input:focus,
        .form-group select:focus {
            border-color: #007aff;
        }

        .form-group button {
            background-color: #007aff;
            color: #ffffff;
            display: block; 
            border: none;
            border-radius: 8px;
            padding: 12px;
            font-size: 16px;
            cursor: pointer;
            width: 60%;
            transition: background-color 0.3s;
            margin: 20px auto;  
        }

        .form-group button:hover {
            background-color: #005bb5;
        }

        .valor-gasto {
            text-align: center;
        }

        .valor-gasto input {
            font-size: 16px;
            width: 50%;
            padding: 12px;
            border: 1px solid #ddd;
            border-radius: 8px;
            text-align: center;
        }

        .button-group {
            display: flex;
            gap: 8px;
            flex-wrap: wrap;
            justify-content: center;
            margin-top: 10px;
        }

        .button-group button {
            background-color: #f0f0f0;
            color: #333;
            border: 1px solid #e0e0e0;
            padding: 10px 15px;
            font-size: 14px;
            border-radius: 6px;
            cursor: pointer;
            flex: 1;
            text-align: center;
            transition: background-color 0.3s, transform 0.3s;
        }

        .button-group button.selected {
            background-color: #007aff;
            color: white;
            transform: scale(1.05);
        }

        .button-group button:hover {
            background-color: #e0e0e0;
        }

        .success-message {
            display: none;
            color: #28a745;
            font-size: 14px;
            text-align: center;
            margin-top: 10px;
        }

        @media (max-width: 375px) {
            .form-container {
                padding: 15px;
            }

            .form-group input,
            .form-group select {
                padding: 10px;
                font-size: 14px;
            }

            .form-group button {
                padding: 10px;
                font-size: 14px;
            }

            .valor-gasto input {
                padding: 10px;
                font-size: 14px;
            }
        }
    </style>
</head>
<body>
    <div class="form-container">
        <h2>Registo de Gastos</h2>
        <form id="gastosForm">
            <div class="form-group">
                <label for="data">Data</label>
                <input type="date" id="data" name="Data" required>
            </div>
            <div class="form-group">
                <label for="categoria">Categoria</label>
                <select id="categoria" name="Categoria" required>
                    <option value="">Selecione...</option>
                </select>
            </div>
            <div class="form-group">
                <label for="subcategoria">Subcategoria</label>
                <select id="subcategoria" name="Subcategoria" required>
                    <option value="">Selecione...</option>
                </select>
            </div>
            <div class="form-group" id="subsubcategoria-container"></div>
            <div class="form-group" id="opcoesAdicionais"></div>
            <div class="form-group valor-gasto">
                <label for="valor">Gasto</label>
                <input type="text" id="valor"name="Valor"placeholder="0000,00 €">
            </div>
            <div class="form-group" id="subsubcategoria-container"></div>
            <div class="form-group" id="opcoesAdicionais"></div>
            <div class="form-group">
                <button type="submit">Efectuar registo</button>
            </div>
        </form>
        <div class="success-message" id="successMessage">Gasto registrado com sucesso!</div>
    </div>

    <script>
        // Estrutura de dados: categorias, subcategorias, sub-subcategorias e campos adicionais
        const dadosGastos = {
            categorias: {
                "1": {
                    name: "Alimentação",
                    subcategorias: {
                        "1.1": { name: "Supermercado", camposAdicionais: ["Descrição"] },
                        "1.2": {
                            name: "Restaurante", 
                            subsubcategorias: {
                                "1.2.1": "Almoço",
                                "1.2.2": "Jantar",
                                "1.2.3": "Lanche"
                            }
                        },
                        "1.3": { name: "Suplementação", camposAdicionais: ["Descrição"],
                            subsubcategorias: {
                                "1.3.1": "Proteina",
                                "1.3.2": "Creatina",
                                "1.3.3": "Cremes para barrar",
                                "1.3.4": "Aveia",
                                "1.3.5": "Outros"
                            }
                        },
                        "1.4": { name: "Capsulas de café"}
                    }
                },
                "2": {
                    name: "Saúde",
                    subcategorias: {
                        "2.1": { name: "Consulta", camposAdicionais: ["Especialidade", "Observações"] },
                        "2.2": { name: "Exames", camposAdicionais: ["Descrição do Exame"] },
                        "2.3": { name: "Medicamentos", camposAdicionais: ["Descrição dos medicamentos"] },
                        "2.4": {name: "Oftalmologia",
                            subsubcategorias: {
                                "2.4.1": "Lentes",
                                "2.4.2": "Óculos",
                                "2.4.3": "Outros"
                            }
                        },
                        "2.5": { name: "Nutricionista"}
                    }
                },
                "3": {name: "Desporto",
                    subcategorias: {
                        "3.1": { name: "Ginásio" },
                        "3.2": {
                            name: "Equipamento",camposAdicionais: ["Descrição"],
                            subsubcategorias: {
                                "3.2.1": "Vestuário",
                                "3.2.2": "Acessórios"
                            }
                        },
                        "3.3":{name: "Calçado",
                        subsubcategorias:{
                            "3.3.1": "Futebol",
                            "3.3.2": "Futsal",
                            "3.3.3": "Desporto geral"
                            }   
                        },
                        "3.4":{name: "Padel",
                        subsubcategorias:{
                           "3.4.1": "Aluguer de campo",
                           "3.4.2": "Raquete",
                           "3.4.3": "Acessórios"
                        }
                        }
                    }
                },
                "4": {
            name: "Vestuário",
            subcategorias: {
                "4.1": { name: "Camisola" },
                "4.2": { name: "Camisa" },
                "4.3": { name: "Casaco" },
                "4.4": { name: "Calças" },
                "4.5": { name: "Boxers" },
                "4.6": { name: "Meias" },
                "4.7": { name: "Polos" },
                "4.8": { name: "T-shirts" },
                "4.9": { name: "Outro", camposAdicionais: ["Descrição"]  }
            }
        },
        "5": {
            name: "Calçado",
            subcategorias: {
                "5.1": { name: "Nike" },
                "5.2": { name: "Adidas" },
                "5.3": { name: "New Balance" },
                "5.4": { name: "Lacoste" },
                "5.5": { name: "Outro", camposAdicionais: ["Descrição"] }
            }
        },
        "6": {
            name: "Automóvel",
            subcategorias: {
                "6.1": { name: "Abastecimento", camposAdicionais: ["Quilômetros Atuais", "Litros Abastecidos"],
                subsubcategorias: {
                                "6.1.1": "Ford Fiesta",
                                "6.1.2": "Toyota Celica",
                                "6.1.3": "Outro"
                            }
                 },
                "6.2": { name: "Portagens",
                subsubcategorias: {
                                "6.1.1": "Ford Fiesta",
                                "6.1.2": "Toyota Celica",
                                "6.1.3": "Outro"
                            }
                 },
                "6.3": { name: "Seguro",
                subsubcategorias: {
                                "6.1.1": "Ford Fiesta",
                                "6.1.2": "Toyota Celica",
                                "6.1.3": "Outro"
                            }
                 },
                "6.4": { name: "Estacionamento",
                subsubcategorias: {
                                "6.1.1": "Ford Fiesta",
                                "6.1.2": "Toyota Celica",
                                "6.1.3": "Outro"
                            }
                 },
                "6.5": { name: "IUC",
                subsubcategorias: {
                                "6.1.1": "Ford Fiesta",
                                "6.1.2": "Toyota Celica",
                                "6.1.3": "Outro"
                            }
                 },
                "6.6": { name: "Manutenção",camposAdicionais: ["Descrição"],
                subsubcategorias: {
                                "6.1.1": "Ford Fiesta",
                                "6.1.2": "Toyota Celica",
                                "6.1.3": "Outro"
                            }
                 },
                "6.7": { name: "Peças", camposAdicionais: ["Descrição"],
                subsubcategorias: {
                                "6.1.1": "Ford Fiesta",
                                "6.1.2": "Toyota Celica",
                                "6.1.3": "Outro"
                            }
                 },
                "6.8": { name: "Pneus", camposAdicionais: ["Quilômetros Atuais", "Descrição"],
                subsubcategorias: {
                                "6.1.1": "Ford Fiesta",
                                "6.1.2": "Toyota Celica",
                                "6.1.3": "Outro"
                            }
                 },
                "6.9": { name: "Avarias", camposAdicionais: ["Descrição"],
                subsubcategorias: {
                                "6.1.1": "Ford Fiesta",
                                "6.1.2": "Toyota Celica",
                                "6.1.3": "Outro"
                            }
                 },
                "6.10": { name: "Multas", camposAdicionais: ["Descrição"],
                subsubcategorias: {
                                "6.1.1": "Ford Fiesta",
                                "6.1.2": "Toyota Celica",
                                "6.1.3": "Outro"
                            }
                 },
                "6.11": { name: "Outro", camposAdicionais: ["Descrição"],
                subsubcategorias: {
                                "6.1.1": "Ford Fiesta",
                                "6.1.2": "Toyota Celica",
                                "6.1.3": "Outro"
                            }
                 }
            }
        },
        "7": {name: "Casa", 
            subcategorias: {
                "7.1": { name: "Renda", camposAdicionais: ["Descrição"]},
                "7.2": { name: "Despesas Gerais", camposAdicionais: ["Descrição"]}
            }
        },
        "8": {
            name: "Lazer", 
            subcategorias: {
                "8.1": { name: "Café/Bar", camposAdicionais: ["Descrição"] },
                "8.2": { name: "Cinema", camposAdicionais: ["Descrição"] },
                "8.3": { name: "Viagens", camposAdicionais: ["Descrição"] },
                "8.4": { name: "Férias", camposAdicionais: ["Descrição"] },
                "8.5": { name: "Karts", camposAdicionais: ["Descrição"] }
            }
        },
        "9": {
            name: "Cuidados Pessoais", 
            subcategorias: {
                "9.1": { name: "Cabeleireiro", camposAdicionais: ["Descrição"]  },
                "9.2": { name: "Depilação", camposAdicionais: ["Descrição"]  },
                "9.3": { name: "Perfumes", camposAdicionais: ["Descrição"]  }
            }
        },
        "10": {
            name: "Eletrônica e tecnologia",
            subcategorias: {
                "10.1": { name: "Computador", camposAdicionais: ["Descrição"]  },
                "10.2": { name: "Telemóvel", camposAdicionais: ["Descrição"]  },
                "10.3": { name: "Eletrodoméstico", camposAdicionais: ["Descrição"]  },
                "10.4": { name: "3D Printing", camposAdicionais: ["Descrição"]  },
                "10.5": { name: "Outro", camposAdicionais: ["Descrição"]  }
            }
        },
        "11": {
            name: "Jogo",
            subcategorias: {
                "11.1": { name: "Raspadinha"  },
                "11.2": { name: "Euromilhões"  },
                "11.3": { name: "Apostas"  },
                "12.4": { name: "Outro" }
            }
        },
        "12": {
            name: "Banco",
            subcategorias: {
                "12.1": { name: "Manutenção de conta"  },
                "12.2": { name: "Comissão MBway"  },
                "12.3": { name: "Outro" }
            }
        },
        "13": {
            name: "Investimentos",
            subcategorias: {
                "13.1": { name: "XTB", camposAdicionais: ["Descrição"]  },
                "13.2": { name: "PPR", camposAdicionais: ["Descrição"]  },
                "13.3": { name: "Outro", camposAdicionais: ["Descrição"] }
            }
        }
            }
        };
        // Função para definir a data atual no campo de data
        document.addEventListener("DOMContentLoaded", function () {
            const dataInput = document.getElementById("data");
            const hoje = new Date();
            const dataFormatada = hoje.toISOString().split("T")[0]; // Formato YYYY-MM-DD
            dataInput.value = dataFormatada;
        });
        
        // Função para preencher as opções de categorias
        function preencherCategorias() {
            const categoriaSelect = document.getElementById("categoria");
            Object.keys(dadosGastos.categorias).forEach(categoriaKey => {
                const option = document.createElement("option");
                option.value = categoriaKey;
                option.textContent = dadosGastos.categorias[categoriaKey].name;
                categoriaSelect.appendChild(option);
            });
        }

        // Função para preencher as opções de subcategorias
        function preencherSubcategorias(categoriaKey) {
            const subcategoriaSelect = document.getElementById("subcategoria");
            subcategoriaSelect.innerHTML = `<option value="">Selecione...</option>`;
            const subcategorias = dadosGastos.categorias[categoriaKey]?.subcategorias || {};
            Object.keys(subcategorias).forEach(subcategoriaKey => {
                const option = document.createElement("option");
                option.value = subcategoriaKey;
                option.textContent = subcategorias[subcategoriaKey].name;
                subcategoriaSelect.appendChild(option);
            });
        }

        // Função para mostrar as sub-subcategorias
        function mostrarSubsubcategorias(categoriaKey, subcategoriaKey) {
            const subsubcategoriaContainer = document.getElementById("subsubcategoria-container");
            subsubcategoriaContainer.innerHTML = ""; // Limpar área anterior
            const subsubcategorias = dadosGastos.categorias[categoriaKey]?.subcategorias[subcategoriaKey]?.subsubcategorias || {};
            if (Object.keys(subsubcategorias).length > 0) {
                const buttonGroup = document.createElement("div");
                buttonGroup.classList.add("button-group");
                Object.entries(subsubcategorias).forEach(([key, value]) => {
                    const button = document.createElement("button");
                    button.type = "button";
                    button.classList.add("subsubcategoria-btn");
                    button.textContent = value;
                    button.addEventListener("click", () => {
                        document.querySelectorAll(".subsubcategoria-btn").forEach(btn => btn.classList.remove("selected"));
                        button.classList.add("selected");
                    });
                    buttonGroup.appendChild(button);
                });
                subsubcategoriaContainer.appendChild(buttonGroup);
            }
        }

        // Função para mostrar campos adicionais
        function mostrarCamposAdicionais(categoriaKey, subcategoriaKey) {
            const opcoesAdicionais = document.getElementById("opcoesAdicionais");
            opcoesAdicionais.innerHTML = ""; // Limpar campos adicionais
            const campos = dadosGastos.categorias[categoriaKey]?.subcategorias[subcategoriaKey]?.camposAdicionais || [];
            campos.forEach(campo => {
                opcoesAdicionais.innerHTML += `
                    <div class="form-group">
                        <label for="${campo}">${campo}</label>
                        <input type="text" id="${campo}" name="${campo}" placeholder="Preencha este campo...">
                    </div>
                `;
            });
        }

        // Evento para selecionar a categoria
        document.getElementById("categoria").addEventListener("change", function () {
            const categoriaKey = this.value;
            preencherSubcategorias(categoriaKey);
            document.getElementById("subsubcategoria-container").innerHTML = ""; // Limpar sub-subcategorias
            document.getElementById("opcoesAdicionais").innerHTML = ""; // Limpar campos adicionais
        });

        // Evento para selecionar a subcategoria
        document.getElementById("subcategoria").addEventListener("change", function () {
            const categoriaKey = document.getElementById("categoria").value;
            const subcategoriaKey = this.value;
            mostrarSubsubcategorias(categoriaKey, subcategoriaKey);
            mostrarCamposAdicionais(categoriaKey, subcategoriaKey);
        });

        // Inicializa a categoria e subcategoria com o primeiro valor
        document.addEventListener("DOMContentLoaded", function () {
            preencherCategorias();
        });
        document.getElementById("gastosForm").addEventListener("submit", function (event) {
    event.preventDefault(); // Evita o reload da página ao submeter o formulário

    const data = document.getElementById("data").value;
    // Captura o texto do nome da categoria selecionada
    const categoriaSelect = document.getElementById("categoria");
    const categoriaNome = categoriaSelect.options[categoriaSelect.selectedIndex].textContent;

    // Captura o texto do nome da subcategoria selecionada
    const subcategoriaSelect = document.getElementById("subcategoria");
    const subcategoriaNome = subcategoriaSelect.options[subcategoriaSelect.selectedIndex]
        ? subcategoriaSelect.options[subcategoriaSelect.selectedIndex].textContent
        : "";
    // Sub-subcategoria (botão selecionado)
    const subsubcategoriaBtn = document.querySelector(".subsubcategoria-btn.selected");
    const subsubcategoria = subsubcategoriaBtn ? subsubcategoriaBtn.textContent : "";

    // Campos adicionais (pegar valores preenchidos)
    const camposAdicionais = {};
    const camposAdicionaisInputs = document.querySelectorAll("#opcoesAdicionais input");
    camposAdicionaisInputs.forEach(input => {
        camposAdicionais[input.name] = input.value || "";
    });

    // Valor
    const valor = document.getElementById("valor").value;

    // Montar os dados para envio
    const dados = {
        Data: data,
        Categoria: categoriaNome,
        Subcategoria: subcategoriaNome,
        Subsubcategoria: subsubcategoria,
        Valor: valor,
        ...camposAdicionais // Adiciona cada campo adicional separadamente
    };

    // Enviar dados ao Google Apps Script
    fetch("https://script.google.com/macros/s/AKfycbyq76ezXA8GFMMljzkRBTtDaXOu5PS5yxHMmg/exec", {
        method: "POST",
        headers: {
            "Content-Type": "application/x-www-form-urlencoded"
        },
        body: new URLSearchParams(dados).toString()
    })
    .then(response => response.text())
    .then(result => {
        console.log(result);
        document.getElementById("successMessage").style.display = "block";
    })
    .catch(error => console.error("Erro:", error));
});
    </script>
</body>
</html>
