# eduardalima5

```python
class Eduarda:
    def __init__(self):
        self.nome = "Maria Eduarda Lima Mota"
        self.username = "eduardalima5"
        self.pronomes = "ela/dela"
        self.formacao = "Ciência da Computação - UFC"
        self.area = [
            "Desenvolvimento Back-end",
            "Ciência de Dados",
            "Inteligência Artificial"
        ]

        self.sobre = """
        Sou estudante de Ciência da Computação na UFC, com interesse em
        desenvolvimento de software, especialmente back-end, além de projetos
        em ciência de dados e inteligência artificial.
        """

        self.experiencia = [
            "Desenvolvimento back-end com Java",
            "Manutenção e evolução de sistemas",
            "Implementação de funcionalidades",
            "Integração de dados",
            "Projetos com Python e Machine Learning"
        ]

        self.linguagens = [
            "Java",
            "Python",
            "C++",
            "Haskell",
            "MATLAB"
        ]

        self.bibliotecas_frameworks = [
            "Spring Boot",
            "Hibernate",
            "Pandas",
            "NumPy",
            "Scikit-learn",
            "Streamlit"
        ]

        self.ferramentas = [
            "Git",
            "GitHub",
            "PostgreSQL",
            "Jupyter",
            "VS Code"
        ]

    @property
    def foco_atual(self):
        return [
            "Aprimorar habilidades em desenvolvimento back-end",
            "Construir projetos práticos com Java e Python",
            "Explorar Machine Learning e análise de dados"
        ]

    @property
    def contato(self):
        return {
            "github": "github.com/eduardalima5",
            "linkedin": "linkedin.com/in/SEU-LINKEDIN",
            "email": "seuemail@exemplo.com"
        }


me = Eduarda()
