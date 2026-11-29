*class ObjetoDAO:

    def __init__(self):
        self.objetos = []
        self.proximo_id = 1

    def inserir(self, dados):
        objeto = dados.copy()
        objeto["id"] = self.proximo_id

        self.objetos.append(objeto)
        self.proximo_id += 1

        return objeto

    def listar(self):
        return self.objetos.copy()

    def procurar_por_id(self, id):
        for objeto in self.objetos:
            if objeto["id"] == id:
                return objeto

        return None

    def alterar(self, id, dados):
        objeto = self.procurar_por_id(id)

        if objeto is None:
            return None

        objeto.update(dados)

        return objeto

    def apagar(self, id):
        objeto = self.procurar_por_id(id)

        if objeto is None:
            return False

        self.objetos.remove(objeto)

        return True


objeto_dao = ObjetoDAO()
from werkzeug.security import generate_password_hash, check_password_hash


class AdministradorDAO:

    def __init__(self):
        self.administradores = []
        self.proximo_id = 1

    def inserir(self, dados):
        nome = dados.get("nome")
        nome_usuario = dados.get("nome_usuario")
        senha = dados.get("senha")

        if not nome or not nome_usuario or not senha:
            raise ValueError("Preencha nome, usuário e senha.")

        for admin in self.administradores:
            if admin["nome_usuario"] == nome_usuario:
                raise ValueError("Este usuário já existe.")

        administrador = {
            "id": self.proximo_id,
            "nome": nome,
            "nome_usuario": nome_usuario,
            "senha_hash": generate_password_hash(senha)
        }

from flask import Blueprint, jsonify, request

from dao.objeto_dao import objeto_dao
from dao.administrador_dao import administrador_dao


rest_bp = Blueprint("rest", __name__, url_prefix="/api")


# EQUIPAMENTOS

@rest_bp.route("/equipamentos", methods=["POST"])
def inserir_equipamento():
    dados = request.get_json(silent=True)

    if not isinstance(dados, dict) or not dados.get("patrimonio") or not dados.get("tipo"):
        return jsonify({"erro": "Informe patrimônio e tipo."}), 400

    equipamento = objeto_dao.inserir(dados)

    return jsonify(equipamento), 201


@rest_bp.route("/equipamentos", methods=["GET"])
def listar_equipamentos():
    return jsonify(objeto_dao.listar()), 200


@rest_bp.route("/equipamentos/<int:id>", methods=["GET"])
def procurar_equipamento(id):
    equipamento = objeto_dao.procurar_por_id(id)

    if equipamento is None:
        return jsonify({"erro": "Equipamento não encontrado."}), 404

    return jsonify(equipamento), 200


@rest_bp.route("/equipamentos/<int:id>", methods=["PUT"])
def alterar_equipamento(id):
    dados = request.get_json(silent=True)

    if not isinstance(dados, dict):
        return jsonify({"erro": "Envie os dados em JSON."}), 400

    equipamento = objeto_dao.alterar(id, dados)

    if equipamento is None:
        return jsonify({"erro": "Equipamento não encontrado."}), 404

    return jsonify(equipamento), 200


@rest_bp.route("/equipamentos/<int:id>", methods=["DELETE"])
def apagar_equipamento(id):
    apagado = objeto_dao.apagar(id)

    if not apagado:
        return jsonify({"erro": "Equipamento não encontrado."}), 404

    return jsonify({"mensagem": "Equipamento apagado."}), 200


# ADMINISTRADORES

@rest_bp.route("/administradores", methods=["POST"])
def inserir_administrador():
    dados = request.get_json(silent=True)

    if not isinstance(dados, dict):
        return jsonify({"erro": "Envie os dados em JSON."}), 400

    try:
        administrador = administrador_dao.inserir(dados)
        return jsonify(administrador), 201
    except ValueError as erro:
        return jsonify({"erro": str(erro)}), 400


@rest_bp.route("/administradores", methods=["GET"])
def listar_administradores():
    return jsonify(administrador_dao.listar()), 200


@rest_bp.route("/administradores/<int:id>", methods=["GET"])
def procurar_administrador(id):
    administrador = administrador_dao.procurar_por_id(id)

    if administrador is None:
        return jsonify({"erro": "Administrador não encontrado."}), 404

    return jsonify(administrador), 200


@rest_bp.route("/administradores/<int:id>", methods=["PUT"])
def alterar_administrador(id):
    dados = request.get_json(silent=True)

    if not isinstance(dados, dict):
        return jsonify({"erro": "Envie os dados em JSON."}), 400

    try:
        administrador = administrador_dao.alterar(id, dados)

        if administrador is None:
            return jsonify({"erro": "Administrador não encontrado."}), 404

        return jsonify(administrador), 200
    except ValueError as erro:
        return jsonify({"erro": str(erro)}), 400


@rest_bp.route("/administradores/<int:id>", methods=["DELETE"])
def apagar_administrador(id):
    apagado = administrador_dao.apagar(id)

    if not apagado:
        return jsonify({"erro": "Administrador não encontrado."}), 404

    return jsonify({"mensagem": "Administrador apagado."}), 200
