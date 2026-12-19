# Requisitos funcionais

## Histórias de utilizador

1. Como aluno, quero consultar as salas disponíveis, para escolher uma sala adequada ao meu estudo.
2. Como aluno, quero reservar uma sala numa data e intervalo válidos, para garantir um espaço de estudo.
3. Como aluno, quero consultar as minhas reservas futuras, para saber quais são os meus próximos horários reservados.
4. Como aluno, quero cancelar uma das minhas reservas futuras, para libertar o horário quando já não precisar da sala.
5. Como aluno, quero ver uma indicação clara quando uma reserva não é válida, para corrigir a data, o horário ou a duração.
6. Como admin, quero consultar todas as reservas, para acompanhar a utilização das salas.
7. Como admin, quero cancelar uma reserva existente antes do respetivo início, para gerir situações excepcionais.
8. Como admin, quero gerir as salas e o respetivo horário de funcionamento, para manter o sistema de reservas atualizado.

## Regras de negócio

1. R01: reservas em blocos de 30 minutos (início e fim às :00 ou :30).
2. R02: duração entre 30 minutos e 2 horas.
3. R03: só dentro do horário da sala, em hora de Lisboa.
4. R04: nada no passado nem com mais de 14 dias de antecedência.
5. R05: uma sala não pode ter duas reservas ativas sobrepostas.
6. R06: cada aluno tem no máximo 2 reservas futuras ativas.
7. R07: só o dono ou um admin pode cancelar uma reserva, e só antes do início.
8. R08: uma reserva cancelada deixa de estar ativa e passa imediatamente a estar disponível para novas reservas no respetivo período.
9. R09: reservas só podem ser criadas para salas existentes e com identificador de aluno válido.
10. R10: o início e o fim das reservas são armazenados com informação de fuso horário e apresentados em hora de Lisboa.