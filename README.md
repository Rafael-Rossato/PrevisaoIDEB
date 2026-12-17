**Scripts do TCC**

Scripts desenvolvidos para o Trabalho de Conclusão de Curso (TCC) do curso de Licenciatura em Computação da Universidade Federal do Paraná (UFPR).
Sobre o trabalho

Este repositório contém os scripts utilizados no trabalho o qual primeiramente valida se está funcionando corretamente como o trabalho base que usou os dados de 2021. Em seguida, validado que estava funcional aplicou-se o script e estudos para os dados de 2025

    Script 1 — Pré-processamento e agregação dos dados
    Script 2 — Preparação da Base, Execução do Cenário A, geração de gráficos para comparações, Cenário B, exportação em CSV.

---

**Como ter acesso aos dados :**
Passaram por um processo de transformação. São vários arquivos que precisam ser baixados (sempre no formato CSV) seguindo o roteiro:

    Ideb: Fazer o download da opção ESCOLAS, são três arquivos (Ensino Fundamental Regular - Anos Iniciais, Ensino Fundamental Regular - Anos Finais, Ensino Médio);
    Microdados do censo escolar, disponível em: https://www.gov.br/inep/pt-br/acesso-a-informacao/dados-abertos/microdados/censo-escolar
    (https://www.gov.br/inep/pt-br/acesso-a-informacao/dados-abertos/indicadores-educacionais) você irá baixar os arquivos (sempre a opção Escolas):
        Adequação da formação docente
        Média de alunos por turma
        Percentual de docentes com curso superior
        Média de horas-aulas diária
        Complexidade da gestão da escola
        Esforço Docente
        Regularidade Docente
        Taxa de distorção idade-série
        Taxa de não resposta
        Taxa de rendimento

**Links para download:**
- [Microdados do Censo Escolar da Educação Básica (Inep)](https://www.gov.br/inep/pt-br/acesso-a-informacao/dados-abertos/microdados/censo-escolar)
- [Indicadores Educacionais (Inep)](https://www.gov.br/inep/pt-br/acesso-a-informacao/dados-abertos/indicadores-educacionais)


---

Depois de baixar todos esses arquivos é preciso "juntá-los" com o script deste repositório (1_Montagem_Bases_INEP.ipynb). Esse script em anexo salva os dados por etapa de ensino (DADOS_INEP_EF_AI e DADOS_INEP_EF_AF). 
    
Autor
Rafael Henrique Rossato

Coorientador
Alexandre Prusche Zuge

Coorientador
Prof. Dr. Rogério Ferreira da Silva


Instituição
Universidade Federal do Paraná (UFPR) — Licenciatura em Computação
