-- =========================================
-- APAGAR E CRIAR BANCO
-- =========================================
DROP DATABASE IF EXISTS biblioteca;
CREATE DATABASE biblioteca;
USE biblioteca;

-- =========================================
-- TABELA ALUNO
-- =========================================
CREATE TABLE Aluno (
    id_aluno INT PRIMARY KEY AUTO_INCREMENT,
    nome VARCHAR(100) NOT NULL,
    cpf VARCHAR(14) UNIQUE NOT NULL,
    email VARCHAR(100),
    curso VARCHAR(100)
);

-- =========================================
-- TABELA AUTOR
-- =========================================
CREATE TABLE Autor (
    id_autor INT PRIMARY KEY AUTO_INCREMENT,
    nome VARCHAR(100) NOT NULL,
    nacionalidade VARCHAR(50)
);

-- =========================================
-- TABELA EDITORA
-- =========================================
CREATE TABLE Editora (
    id_editora INT PRIMARY KEY AUTO_INCREMENT,
    nome VARCHAR(100) NOT NULL,
    cidade VARCHAR(100)
);

-- =========================================
-- TABELA LIVRO
-- =========================================
CREATE TABLE Livro (
    id_livro INT PRIMARY KEY AUTO_INCREMENT,
    titulo VARCHAR(150) NOT NULL,
    ano_publicacao INT,
    id_autor INT,
    id_editora INT,
    FOREIGN KEY (id_autor) REFERENCES Autor(id_autor) ON DELETE CASCADE,
    FOREIGN KEY (id_editora) REFERENCES Editora(id_editora) ON DELETE CASCADE
);

-- =========================================
-- TABELA EMPRESTIMO (COM CASCADE)
-- =========================================
CREATE TABLE Emprestimo (
    id_emprestimo INT PRIMARY KEY AUTO_INCREMENT,
    id_aluno INT,
    id_livro INT,
    data_emprestimo DATE,
    data_devolucao DATE,
    FOREIGN KEY (id_aluno) REFERENCES Aluno(id_aluno) ON DELETE CASCADE,
    FOREIGN KEY (id_livro) REFERENCES Livro(id_livro) ON DELETE CASCADE
);

-- =========================================
-- INSERÇÃO DE DADOS
-- =========================================

INSERT INTO Aluno (nome, cpf, email, curso) VALUES
('João Silva','111.111.111-11','joao@email.com','ADS'),
('Maria Souza','222.222.222-22','maria@email.com','ADS'),
('Carlos Lima','333.333.333-33','carlos@email.com','Redes'),
('Ana Costa','444.444.444-44','ana@email.com','ADS'),
('Pedro Rocha','555.555.555-55','pedro@email.com','Redes'),
('Julia Alves','666.666.666-66','julia@email.com','ADS'),
('Bruno Dias','777.777.777-77','bruno@email.com','ADS'),
('Larissa Melo','888.888.888-88','larissa@email.com','Redes'),
('Rafael Nunes','999.999.999-99','rafael@email.com','ADS'),
('Camila Torres','101.101.101-10','camila@email.com','ADS');

INSERT INTO Autor (nome, nacionalidade) VALUES
('Machado de Assis','Brasileiro'),
('Clarice Lispector','Brasileira'),
('J.K. Rowling','Britânica'),
('George Orwell','Britânico'),
('J.R.R. Tolkien','Britânico'),
('Paulo Coelho','Brasileiro'),
('Graciliano Ramos','Brasileiro'),
('Stephen King','Americano'),
('Dan Brown','Americano'),
('Agatha Christie','Britânica');

INSERT INTO Editora (nome, cidade) VALUES
('Saraiva','São Paulo'),
('Rocco','Rio de Janeiro'),
('Companhia das Letras','São Paulo'),
('Intrínseca','Rio de Janeiro'),
('Record','Rio de Janeiro'),
('Sextante','São Paulo'),
('Atlas','São Paulo'),
('Moderna','São Paulo'),
('FTD','São Paulo'),
('Globo Livros','Rio de Janeiro');

INSERT INTO Livro (titulo, ano_publicacao, id_autor, id_editora) VALUES
('Dom Casmurro',1899,1,1),
('A Hora da Estrela',1977,2,3),
('Harry Potter',1997,3,2),
('1984',1949,4,5),
('O Hobbit',1937,5,4),
('O Alquimista',1988,6,6),
('Vidas Secas',1938,7,3),
('It',1986,8,2),
('Código Da Vinci',2003,9,4),
('Assassinato no Expresso Oriente',1934,10,5);

INSERT INTO Emprestimo (id_aluno, id_livro, data_emprestimo, data_devolucao) VALUES
(1,1,'2026-01-01','2026-01-10'),
(2,3,'2026-01-05','2026-01-15'),
(3,5,'2026-01-07','2026-01-20'),
(4,2,'2026-01-10','2026-01-18'),
(5,4,'2026-01-11','2026-01-25'),
(6,6,'2026-01-12','2026-01-22'),
(7,7,'2026-01-13','2026-01-23'),
(8,8,'2026-01-14','2026-01-30'),
(9,9,'2026-01-15','2026-01-28'),
(10,10,'2026-01-16','2026-01-29');

-- =========================================
-- 5 UPDATE
-- =========================================
UPDATE Aluno SET curso = 'Engenharia' WHERE id_aluno = 1;
UPDATE Livro SET ano_publicacao = 2000 WHERE id_livro = 3;
UPDATE Editora SET cidade = 'Fortaleza' WHERE id_editora = 1;
UPDATE Autor SET nacionalidade = 'Inglês' WHERE id_autor = 4;
UPDATE Emprestimo SET data_devolucao = '2026-02-01' WHERE id_emprestimo = 1;

-- =========================================
-- 5 DELETE (AGORA SEM ERRO)
-- =========================================
DELETE FROM Livro WHERE id_livro = 9;
DELETE FROM Aluno WHERE id_aluno = 10;
DELETE FROM Autor WHERE id_autor = 9;
DELETE FROM Editora WHERE id_editora = 9;
DELETE FROM Emprestimo WHERE id_emprestimo = 5;

-- =========================================
-- 5 SELECT COM JOIN
-- =========================================

SELECT L.titulo, A.nome AS autor
FROM Livro L
JOIN Autor A ON L.id_autor = A.id_autor;

SELECT L.titulo, E.nome AS editora
FROM Livro L
JOIN Editora E ON L.id_editora = E.id_editora;

SELECT A.nome, E.data_emprestimo
FROM Emprestimo E
JOIN Aluno A ON E.id_aluno = A.id_aluno;

SELECT A.nome, L.titulo
FROM Emprestimo E
JOIN Aluno A ON E.id_aluno = A.id_aluno
JOIN Livro L ON E.id_livro = L.id_livro;

SELECT L.titulo, A.nome AS autor, E.nome AS editora
FROM Livro L
JOIN Autor A ON L.id_autor = A.id_autor
JOIN Editora E ON L.id_editora = E.id_editora;
