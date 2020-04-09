`Welcome to the curses-GraphQl wiki!

# Para ver todos los estudiantes
{
  estudiantes{
    id
    name
    email
    website
    courses{
      id
      title
    
    }
  }
}

# Para ver un estudiante
{
  estudiante(id:2){
    id
    name
    email
    website
    courses{
      id
      title
    
    }
  }
}

# Para ver todos los cursos
{
  cursos{
    id
    title
    time
    clases
  }
}

# Para ver un solo curso
{
  curso(id:5){
    id
    title
    time
    clases
    description
    path
    teacher
    
  }
}

# Para agregar un curso
mutation nuevoCurso($curso: CursoInput!){
  cursoNuevo(curso: $curso){
    id
    title
  }
}
//query variables
{
  "curso": {
    "title": "Curso de GraphQL",
    "description": "VAmos a aprender GraphQL desde cero",
    "clases": 300,
    "time": 34.8,
    "logo": "",
    "path": "",
    "level": "EXPERTOS",
    "teacher": "Anarz Mugika"
  }
}

# Para modificar un curso
mutation modificarCurso($curso: CursoInput!){
  modificarCurso(curso: $curso){
    id
    title
  }
}
//Query variables
{
  "curso": {
    "id": "6",
    "title": "Curso de GraphQL",
    "description": "VAmos a aprender GraphQL desde cero",
    "clases": 123,
    "time": 34.8,
    "logo": "",
    "path": "",
    "level": "EXPERTOS",
    "teacher": "Anarz Mugika"
  }
}


# Para borrar un curso
mutation borrarCurso($curso: ID!){
  eliminarCurso(id: $curso){
    id
    title
  }
}
//query variables
{
  "curso": "4"
}
`

