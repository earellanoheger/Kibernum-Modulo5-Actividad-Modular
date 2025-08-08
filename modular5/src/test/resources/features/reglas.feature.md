@reglas
Feature: Validación de reglas clínicas

  Scenario: Edad menor a 12 años
    Given que estoy logueado como médico
    When ingreso los siguientes datos de la ficha:
      | campo       | valor         |
      | nombre      | Ana López     |
      | diagnostico |               |
      | edad        | 10            |
      | tratamiento | Jarabe infantil|
    Then el diagnóstico debe ser "Pediátrico"

  Scenario: Tratamiento vacío
    Given que estoy logueado como médico
    When ingreso los siguientes datos de la ficha:
      | campo       | valor         |
      | nombre      | Carlos Díaz   |
      | diagnostico | Gripe         |
      | edad        | 25            |
      | tratamiento |               |
    Then no debería poder guardar la ficha
