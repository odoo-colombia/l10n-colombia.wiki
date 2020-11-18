# Objetivo:

Con el propósito de avanzar hacia la consolidación del proyecto de localización funcional para Colombia de la suite de aplicaciones de negocios Odoo, hemos considerado útil habilitar esta wiki para que, de manera conjunta y progresiva, elaboremos una lista de requerimientos funcionales.

Elaborar una lista de requerimientos funcionales puede servir para:

1. Identificar la brecha (gap) entre las funcionalidades incorporadas en la versión estándar de Odoo y las necesidades concretas de sus usuarios en Colombia.
2. Identificar de manera puntual los cambios que se deben realizar para dar cumplimiento a exigencias de orden legal, sean estas de carácter contable, fiscal, comercial, legal o de cualquier otra clase.
3. Tener una visión global sobre el esfuerzo que será necesario realizar para lograr una localización funcional aceptable.
4. Facilitar el trabajo de los miembros de la comunidad expertos en desarrollo.
5. Propiciar el debate entre los miembros de la comunidad expertos en aspectos funcionales sobre la forma en que se deberían incorporar las funcionalidades requeridas. 
6. Promover la comunicación entre expertos en desarrollo y expertos en aspectos funcionales.
7. Establecer prioridades y metas en el proceso de localización.
8. Identificar de manera anticipada el impacto que podrían tener los cambios a realizar en alguno de los módulos de Odoo sobre los demás.
9. Comunicar de forma clara a los nuevos miembros el trabajo realizado y por realizar.

# Lista de requerimientos funcionales:

La siguiente es una enumeración de requerimientos funcionales realizada con un enfoque global.  La especificación detallada de cada requerimiento se documentará en páginas independientes a las cuales se podrá acceder desde el enlace de cada requerimiento, una vez se encuentre disponible.

## Contabilidad e impuestos:

   * [A1. Facturación electrónica](https://github.com/odooloco/l10n-colombia/wiki/Facturaci%C3%B3n-Electr%C3%B3nica)
   * Estados financieros
   * Retenciones en la fuente y autorretenciones (Renta - ICA)
   * Actualización de datos basados en UVT
   * Declaraciones de impuestos
   * Certificados tributarios
   * Información exógena DIAN
   * Conciliación fiscal
   * Libros de contabilidad (oficiales y auxiliares)
   * Caja menor
   * Actualización automática de tasa de cambio 
   * XBRL

## Nómina:

   * ​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​Planilla Integrada de Liquidación de Aportes - PILA
   * Novedades en el sistema de seguridad social y aportes parafiscales (afiliación, traslado, retiro, IBC, licencias, etc)
   * Tarifas de ARL
   * Actualización de datos basados en SMMLV 
   * Certificado de ingresos y retenciones - Formulario 220
   * Reglas salariales de uso común
   * Retención en la fuente por rentas de trabajo

## PoS:

   *

## Inventario:

   * Kardex

## Fabricación:

  *

# Proceso para el desarrollo de módulos de localización:

1. Realizar especificación detallada del requerimiento funcional.

2. Realizar análisis de brechas (GAP) para identificar modelos a modificar, campos nuevos requeridos y procesos a incorporar. Preferiblemente, hacer este análisis para Odoo Community Edition y Enterprise e indicar de manera expresa la versión sobre la que se está haciendo (v14, v13, v12, etc).

3. Buscar en [OCA Shop](https://odoo-community.org/shop) módulos que podrían cubrir parcial o totalmente las funcionalidades requeridas.

4. Describir la arquitectura propuesta para el desarrollo del módulo.

5. Elaborar mockups para prueba de concepto.

6. Crear repositorio.

7. Invitar a colaboradores.

8. Desarrollar.

# Adopción de los objetivos de la organización OCA - Odoo Community Association

Odoo LoCo adopta como propios los objetivos de la organización OCA - Odoo Community Association y aspira en algún momento ser reconocida por esta organización como la comunidad local de referencia para Colombia.

Para saber más acerca de OCA visitar su sitio web oficial: [https://odoo-community.org/](https://odoo-community.org/)

OCA es una organización sin fines de lucro cuya misión es promover el uso generalizado de Odoo y apoyar el desarrollo colaborativo de las características de Odoo.

Los objetivos de OCA son:

*    Help and promote the collaborative software development of Odoo
*    Encourage the development of Odoo and its features while coordinating and organizing the collaborative work on the software
*    Assist the community while defending its interests and the sustainability of its developments
*    Promote the use of the Odoo solution
*    Facilitate synergies, collaborations, and fund raising efforts
*    Actively collaborate on the definition of the roadmaps of new versions of the tool and their implementation

Para ser consistentes con esta línea de trabajo la comunidad Odoo LoCo evaluará la existencia de módulos OCA que satisfagan parcial o totalmente requerimientos funcionales identificados para Colombia y promoverá su uso.  

Así mismo, el desarrollo de módulos seguirá las orientaciones de OCA: 
* [OCA Guidelines](https://github.com/OCA/odoo-community.org/blob/master/website/Contribution/CONTRIBUTING.rst)
* [OCA Maturity Levels and Development Status Policy](https://github.com/OCA/odoo-community.org/blob/master/website/Contribution/oca_module_lifecycle_development_status.rst)
* [OCA Module Lifecycle - Maintainer Role Policy](https://github.com/OCA/odoo-community.org/blob/master/website/Contribution/oca_module_lifecycle_maintainer_role.rst)
* [OCA Repository Policy](https://github.com/OCA/odoo-community.org/blob/master/website/Contribution/oca_repository_policy.rst)

Como regla general, antes de iniciar el desarrollo de un módulo de localización de odoo para Colombia se debe explorar la tienda de aplicaciones de OCA para identificar módulos existentes que podrían cubrir parcial o totalmente la funcionalidad requerida: [OCA apps](https://odoo-community.org/shop)
