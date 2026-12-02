# Changelog

Todos los cambios notables en este módulo se documentan en este archivo.

El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.0.0/) y el módulo usa [Semantic Versioning](https://semver.org/lang/es/).

## [Unreleased]

## [1.1.0] - 2026-12-01
### Added
- Atributo opcional `manage_value` (default `true`) en `parameter_store_config`. Con `false`, el parámetro se crea con el valor inicial recibido y Terraform ignora los cambios posteriores del valor (`lifecycle.ignore_changes = [value]`), para valores que se pueblan o rotan manualmente.
- Recurso `aws_ssm_parameter.parameter_store_unmanaged` para los parámetros con `manage_value = false`.
- `CHANGELOG.md`.

### Changed
- Los outputs incluyen tanto los parámetros gestionados como los no gestionados.

### Compatibilidad
- Retrocompatible: con el default `manage_value = true` los parámetros existentes se mantienen en `aws_ssm_parameter.parameter_store` con las mismas claves; el plan no muestra cambios.

## [1.0.0]
### Added
- Versión inicial del módulo de Parameter Store.
