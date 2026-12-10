# Pipeline Python

![CI](https://github.com/deivison262942/pipeline-python/actions/workflows/ci.yml/badge.svg)

Projeto de calculadora em Python com integração contínua utilizando GitHub Actions.

## Funcionalidades

- Soma
- Subtração
- Multiplicação
- Divisão
- Tratamento de divisão por zero

## Testes automatizados

O projeto utiliza pytest para validar as operações da calculadora.

## Pipeline CI

O GitHub Actions executa os testes automaticamente.
Se todos passarem, o build gera os pacotes .whl e .tar.gz.

## Executando os testes

python -m pytest -v
## Testes automatizados com Pytest e GitHub Actions
