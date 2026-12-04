# Licencias de Carpgestion Escáner

La app consulta `licencias.json`. Solo códigos y fechas, nunca nombres de clientes.

- **Alta:** añade una línea con un código nuevo, por ejemplo `"ABC-1234": { "activa": true, "plan": "Básico", "usuarios": 3, "hasta": "2027-01-31" },`
- **Renovar:** cambia `hasta` (AAAA-MM-DD).
- **Baja:** pon `"activa": false`.

Cuidado con las comas: cada línea termina en coma salvo la última. Desde el móvil: abre `licencias.json`, toca el lápiz, edita y pulsa *Commit changes*. La app lo nota en unas horas.
