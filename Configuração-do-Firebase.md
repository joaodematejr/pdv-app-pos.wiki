### Regras iniciais do Firestore


rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    
    // Permitir acesso à coleção de usuários onde o UID do documento é igual ao UID do usuário autenticado
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    
    // Permitir acesso à coleção de empresas relacionadas ao usuário autenticado
    match /companies/{companyId} {
      allow read, write: if request.auth != null && resource.data.userId == request.auth.uid;
    }
  }
}
