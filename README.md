# jphalves06-design.github.io
<?xml version="1.0" encoding="UTF-8"?>
<feature_model name="RedeSocial_SPLOT">
<meta>
    <data name="description">Modelo completo da rede social com Marketing e Marketplace.</data>
</meta>
<feature_tree>
:r RedeSocial_SPLOT (root)
	:m Publicacoes (publicacoes)
		:m Criar_Publicacao (criar_publicacao)
		:m Excluir_Publicacao (excluir_publicacao)
		:m Editar_Publicacao (editar_publicacao)
		:o Reels (reels)
		:o Destaques (destaques)
		:o Publicacao_Colaborativa (publicacao_colaborativa)
		:o Melhores_Amigos (melhores_amigos)
	:m Interacoes (interacoes)
		:m Curtir (curtir)
		:m Comentar (comentar)
		:m Compartilhar_Publicacao (compartilhar_publicacao)
		:o Enquetes (enquetes)
		:o Reacoes_com_Emojis (reacoes_emojis)
		:o Mensagens_de_Audio (mensagens_audio)
		:o Transmissoes_ao_Vivo (transmissoes_vivo)
	:m Perfil (perfil)
		:m Visualizar_Perfil (visualizar_perfil)
		:m Editar_Perfil (editar_perfil)
		:m Foto_de_Perfil (foto_perfil)
		:o Tema_Escuro (tema_escuro)
		:o Fixar_Publicacoes (fixar_publicacoes)
		:o Link_na_Bio (link_bio)
	:m Privacidade_Seguranca (privacidade_seguranca)
		:m Bloquear_Usuario (bloquear_usuario)
		:m Denunciar_Conteudo (denunciar_conteudo)
		:o Autenticacao_em_Duas_Etapas (autenticacao_2fa)
		:o Restringir_Usuario (restringir_usuario)
		:o Gerenciar_Sessoes (gerenciar_sessoes)
			:m Visualizar_Dispositivos_Conectados (visualizar_dispositivos)
			:m Encerrar_Sessoes (encerrar_sessoes)
	:m Marketing_Marketplace (marketing_marketplace)
		:m Vendas (vendas)
			:m Cadastrar_Produto (cadastrar_produto)
			:m Gerenciar_Estoque (gerenciar_estoque)
			:m Gerenciar_Pedidos (gerenciar_pedidos)
			:m Catalogo_de_Produtos (catalogo_produtos)
			:o Carrinho_de_Compras (carrinho_compras)
			:o Checkout (checkout)
			:o Cupons_de_Desconto (cupons_desconto)
			:o Frete_e_Entrega (frete_entrega)
			:o Pagamentos_Seguros (pagamentos_seguros)
		:m Divulgacao (divulgacao)
			:m Divulgacao_de_Produtos (divulgacao_produtos)
			:o Anuncios_Patrocinados (anuncios_patrocinados)
			:o Segmentacao_de_Publico (segmentacao_publico)
			:o Lives_de_Vendas (lives_vendas)
			:o Link_de_Afiliado (link_afiliado)
			:o Metricas_e_Relatorios (metricas_relatorios)
			:o Programa_de_Fidelidade (programa_fidelidade)
		:m Reputacao (reputacao)
			:m Avaliacao_de_Produtos (avaliacao_produtos)
			:m Denunciar_Produto (denunciar_produto)
		:o Perfil_de_Vendedor (perfil_vendedor)
</feature_tree>
<constraints>
~excluir_publicacao or criar_publicacao
~editar_publicacao or criar_publicacao
~reels or criar_publicacao
~destaques or criar_publicacao
~publicacao_colaborativa or criar_publicacao
~melhores_amigos or criar_publicacao
~curtir or criar_publicacao
~comentar or criar_publicacao
~compartilhar_publicacao or criar_publicacao
~enquetes or criar_publicacao
~reacoes_emojis or curtir
~mensagens_audio or comentar
~transmissoes_vivo or criar_publicacao
~editar_perfil or visualizar_perfil
~foto_perfil or editar_perfil
~tema_escuro or visualizar_perfil
~fixar_publicacoes or visualizar_perfil
~link_bio or editar_perfil
~bloquear_usuario or visualizar_perfil
~denunciar_conteudo or visualizar_perfil
~restringir_usuario or bloquear_usuario
~gerenciar_sessoes or autenticacao_2fa
~encerrar_sessoes or visualizar_dispositivos
~gerenciar_estoque or cadastrar_produto
~gerenciar_pedidos or cadastrar_produto
~catalogo_produtos or cadastrar_produto
~carrinho_compras or catalogo_produtos
~checkout or carrinho_compras
~checkout or pagamentos_seguros
~cupons_desconto or gerenciar_pedidos
~frete_entrega or gerenciar_pedidos
~divulgacao_produtos or cadastrar_produto
~anuncios_patrocinados or divulgacao_produtos
~segmentacao_publico or anuncios_patrocinados
~lives_vendas or transmissoes_vivo
~link_afiliado or divulgacao_produtos
~metricas_relatorios or divulgacao_produtos
~programa_fidelidade or gerenciar_pedidos
~avaliacao_produtos or gerenciar_pedidos
~denunciar_produto or denunciar_conteudo
~perfil_vendedor or catalogo_produtos
</constraints>
</feature_model>
