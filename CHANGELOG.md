# Changelog — SilentDLCUnlocker [DG Fork]

## [1.6.3] - 2026-11-27
### Alterado
- **Interface Limpa (`gui_mark.lua`):** Removida a coloração vermelha dos ícones de itens/DLCs desbloqueados, mantendo apenas o selo `CHEATER` e os textos informativos.
- **Auto-Updater:** Configurado com sufixo `[DG Fork]` e suporte ao Download Manager do SuperBLT (`dgmods-pd2/SilentDLCUnlocker`).

### Corrigido
- **Proteções contra `nil`:** Adicionadas verificações defensivas em `equip_guard.lua` e `heist_guard.lua` para evitar crashes quando parâmetros de equipamento ou contrato chegam nulos.
