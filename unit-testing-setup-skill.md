# Unit Testing Infrastructure Skill

> **Objetivo**: Guia completo e agnóstico de framework para configurar uma infraestrutura de testes unitários robusta em qualquer aplicação JavaScript ou TypeScript moderna. Baseado em princípios universais do Testing Library e boas práticas de testes.

---

## Filosofia de Testes

### Princípios Fundamentais

1. **Teste comportamento, não implementação**: Testes devem validar o que o usuário vê e interage, não detalhes internos do código.

2. **Quanto mais o teste se parecer com a forma como o software é usado, mais confiança ele fornece**.

3. **Escreva testes que não quebrem quando você refatora**: Se a implementação muda mas o comportamento permanece igual, os testes não devem falhar.

4. **Testes devem ser isolados e independentes**: Cada teste deve poder rodar sozinho sem depender de outros.

5. **Prefira testes de integração leves sobre testes unitários granulares demais**: Teste componentes/módulos completos quando possível.

---

## Stack de Tecnologias Recomendada

### Test Runner
- **Vitest** (recomendado para Vite-based projects)
- **Jest** (alternativa universal)

### Component Testing
- **@testing-library/react** (React)
- **@testing-library/vue** (Vue)
- **@testing-library/angular** (Angular)
- **@testing-library/svelte** (Svelte)

### Utilitários Essenciais
- **@testing-library/user-event**: Simulação realista de interações do usuário
- **@testing-library/jest-dom**: Matchers adicionais para DOM assertions
- **@faker-js/faker**: Geração de dados mock realistas
- **msw** (Mock Service Worker): Mock de APIs (opcional, para testes de integração)

### Environment
- **jsdom**: Ambiente DOM para Node.js
- **happy-dom**: Alternativa mais rápida ao jsdom

### Dependências Base (devDependencies)

```json
{
  "devDependencies": {
    "@faker-js/faker": "^10.x",
    "@testing-library/jest-dom": "^6.x",
    "@testing-library/user-event": "^14.x",
    "@testing-library/[framework]": "^latest",
    "jsdom": "^27.x",
    "vitest": "^3.x"
  }
}
```

---

## Estrutura de Diretórios

### Padrão Recomendado: Co-localização

```
src/
├── test/
│   ├── setup.js                    # Configuração global dos testes
│   └── unit/
│       ├── index.js                # Exports centralizados de utilitários
│       ├── __helpers__/
│       │   ├── flush-promises.js   # Utilitário para resolução de promises
│       │   ├── render-with-providers.js  # Wrapper com providers globais
│       │   └── test-utils.js       # Utilitários gerais de teste
│       └── __mocks__/
│           ├── router.js           # Mock do router (React Router, Vue Router, etc.)
│           ├── i18n.js             # Mock de internacionalização
│           └── services.js         # Factory de mocks para services
├── components/
│   └── button/
│       ├── button.tsx              # Componente
│       └── button.test.tsx         # Teste co-localizado
├── features/
│   └── users/
│       ├── components/
│       │   ├── user-form.tsx
│       │   └── user-form.test.tsx
│       ├── hooks/
│       │   ├── useUsers.ts
│       │   └── useUsers.test.ts
│       └── services/
│           ├── users.service.ts
│           └── users.service.test.ts
└── utils/
    ├── format.utils.ts
    └── format.utils.test.ts
```

### Convenção de Nomenclatura

| Tipo de Arquivo | Padrão |
|----------------|--------|
| Teste unitário | `*.test.ts` ou `*.test.tsx` |
| Teste de integração | `*.integration.test.ts` |
| Mock manual | `__mocks__/*.js` |
| Factory de dados | `*.factory.ts` |

---

## Configuração do Test Runner

### Vitest (vitest.config.js)

```javascript
import { defineConfig, mergeConfig } from 'vitest/config'
import baseConfig from './vite.config'

export default mergeConfig(
  baseConfig,
  defineConfig({
    test: {
      environment: 'jsdom',
      globals: true,
      setupFiles: ['./src/test/setup.js'],
      include: ['src/**/*.test.{ts,tsx,js,jsx}'],
      exclude: ['node_modules', 'dist', 'e2e'],
      coverage: {
        provider: 'v8',
        reporter: ['text', 'html', 'lcov'],
        exclude: ['**/*.test.*', '**/test/**', '**/__mocks__/**'],
      },
    },
  }),
)
```

### Jest (jest.config.js)

```javascript
module.exports = {
  testEnvironment: 'jsdom',
  setupFilesAfterEnv: ['./src/test/setup.js'],
  testMatch: ['**/*.test.{ts,tsx,js,jsx}'],
  moduleNameMapper: {
    '^@/(.*)$': '<rootDir>/src/$1',
    '^test/(.*)$': '<rootDir>/src/test/$1',
  },
  collectCoverageFrom: [
    'src/**/*.{ts,tsx,js,jsx}',
    '!src/**/*.test.*',
    '!src/test/**',
  ],
}
```

---

## Arquivo de Setup Global

### src/test/setup.js

```javascript
// ============================================
// 1. IMPORTAR MATCHERS DO TESTING LIBRARY
// ============================================
import '@testing-library/jest-dom'
// Para Vitest especificamente:
// import '@testing-library/jest-dom/vitest'

// ============================================
// 2. CLEANUP AUTOMÁTICO APÓS CADA TESTE
// ============================================
import { cleanup } from '@testing-library/[framework]'
import { afterEach, vi } from 'vitest' // ou 'jest'

afterEach(() => {
  cleanup()
  vi.clearAllMocks() // ou jest.clearAllMocks()
})

// ============================================
// 3. MOCKS GLOBAIS DE BROWSER APIs
// ============================================

// Mock window.matchMedia (necessário para muitos componentes UI)
Object.defineProperty(window, 'matchMedia', {
  writable: true,
  value: vi.fn().mockImplementation((query) => ({
    matches: false,
    media: query,
    onchange: null,
    addListener: vi.fn(),
    removeListener: vi.fn(),
    addEventListener: vi.fn(),
    removeEventListener: vi.fn(),
    dispatchEvent: vi.fn(),
  })),
})

// Mock ResizeObserver (usado por muitos componentes de UI)
global.ResizeObserver = vi.fn().mockImplementation(() => ({
  observe: vi.fn(),
  unobserve: vi.fn(),
  disconnect: vi.fn(),
}))

// Mock IntersectionObserver (lazy loading, infinite scroll)
global.IntersectionObserver = vi.fn().mockImplementation(() => ({
  observe: vi.fn(),
  unobserve: vi.fn(),
  disconnect: vi.fn(),
}))

// Mock scrollTo (navegação suave)
window.scrollTo = vi.fn()

// ============================================
// 4. SUPRIMIR WARNINGS CONHECIDOS (OPCIONAL)
// ============================================
const originalConsoleError = console.error
vi.spyOn(console, 'error').mockImplementation((...args) => {
  const message = args[0]?.toString() || ''
  
  // Suprimir erros de CSS do jsdom
  if (message.includes('Could not parse CSS stylesheet')) return
  
  // Adicione outros padrões conforme necessário
  originalConsoleError(...args)
})
```

---

## Utilitários Reutilizáveis

### 1. Flush Promises

```javascript
// src/test/unit/__helpers__/flush-promises.js

/**
 * Aguarda todas as promises pendentes serem resolvidas
 * Útil para testar operações assíncronas
 */
const scheduler = typeof setImmediate === 'function' ? setImmediate : setTimeout

export function flushPromises() {
  return new Promise((resolve) => {
    scheduler(resolve)
  })
}
```

### 2. Render with Providers (Wrapper Pattern)

```javascript
// src/test/unit/__helpers__/render-with-providers.js

/**
 * CONCEITO: Wrapper que envolve componentes com todos os providers necessários
 * 
 * ADAPTE para seu framework:
 * - React: Context providers, Redux/Zustand, React Query, Router
 * - Vue: Pinia, Vue Router, Vue I18n
 * - Angular: TestBed com módulos necessários
 */

// ===== EXEMPLO REACT =====
import { render } from '@testing-library/react'
import { BrowserRouter } from 'react-router-dom'
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import { I18nextProvider } from 'react-i18next'
import i18n from './mock-i18n'

export function renderWithProviders(ui, options = {}) {
  const {
    route = '/',
    initialState = {},
    ...renderOptions
  } = options

  // Configurar rota inicial
  window.history.pushState({}, 'Test page', route)

  // Criar QueryClient para cada teste (isolamento)
  const queryClient = new QueryClient({
    defaultOptions: {
      queries: { retry: false },
      mutations: { retry: false },
    },
  })

  function AllProviders({ children }) {
    return (
      <QueryClientProvider client={queryClient}>
        <I18nextProvider i18n={i18n}>
          <BrowserRouter>
            {children}
          </BrowserRouter>
        </I18nextProvider>
      </QueryClientProvider>
    )
  }

  return {
    ...render(ui, { wrapper: AllProviders, ...renderOptions }),
    queryClient,
  }
}

// ===== EXEMPLO VUE =====
/*
import { render } from '@testing-library/vue'
import { createTestingPinia } from '@pinia/testing'
import { createRouter, createMemoryHistory } from 'vue-router'
import i18n from './mock-i18n'

export async function renderWithProviders(component, options = {}) {
  const {
    props = {},
    initialRoute = '/',
    initialState = {},
    routes = [{ path: '/', component: { template: '<div />' } }],
    ...renderOptions
  } = options

  const router = createRouter({
    history: createMemoryHistory(),
    routes,
  })
  await router.push(initialRoute)
  await router.isReady()

  const pinia = createTestingPinia({ initialState })

  return render(component, {
    props,
    global: {
      plugins: [router, pinia, i18n],
      ...renderOptions.global,
    },
    ...renderOptions,
  })
}
*/
```

### 3. Factory de Mock Services

```javascript
// src/test/unit/__helpers__/mock-service-factory.js

import { vi } from 'vitest'

/**
 * Cria um mock service com métodos que retornam respostas padrão
 * Padrão de resposta: { data, error }
 */
export function createMockService(methods) {
  const service = {}

  for (const methodName of Object.keys(methods)) {
    service[methodName] = vi.fn().mockResolvedValue({
      data: null,
      error: null,
    })
  }

  return service
}

/**
 * Helper para configurar resposta de sucesso
 */
export function mockSuccess(mockFn, data) {
  mockFn.mockResolvedValue({ data, error: null })
}

/**
 * Helper para configurar resposta de erro
 */
export function mockError(mockFn, error) {
  mockFn.mockResolvedValue({ data: null, error })
}

/**
 * Helper para simular loading lento
 */
export function mockPending(mockFn, resolveWith, delay = 100) {
  mockFn.mockImplementation(() => 
    new Promise((resolve) => 
      setTimeout(() => resolve(resolveWith), delay)
    )
  )
}
```

### 4. Data Factories com Faker

```javascript
// src/test/unit/__helpers__/factories/user.factory.js

import { faker } from '@faker-js/faker'

/**
 * Factory para criar dados de usuário mock
 * Uso: createMockUser({ name: 'Custom Name' })
 */
export function createMockUser(overrides = {}) {
  return {
    id: faker.string.uuid(),
    name: faker.person.fullName(),
    email: faker.internet.email(),
    avatar: faker.image.avatar(),
    role: faker.helpers.arrayElement(['admin', 'user', 'guest']),
    status: faker.helpers.arrayElement(['active', 'inactive', 'pending']),
    createdAt: faker.date.past().toISOString(),
    updatedAt: faker.date.recent().toISOString(),
    ...overrides,
  }
}

/**
 * Factory para criar lista de usuários
 */
export function createMockUsers(count = 5, overrides = {}) {
  return Array.from({ length: count }, () => createMockUser(overrides))
}

/**
 * Factory para resposta paginada
 */
export function createPaginatedResponse(items, total = null) {
  return {
    data: items,
    meta: {
      total: total ?? items.length,
      page: 1,
      pageSize: items.length,
      totalPages: 1,
    },
  }
}
```

### 5. Mock de Router

```javascript
// src/test/unit/__mocks__/router.js

import { vi } from 'vitest'

/**
 * Mock genérico para hooks de router
 * Adapte para seu framework específico
 */

// Valores padrão do mock
const defaultRoute = {
  path: '/',
  name: 'home',
  params: {},
  query: {},
  hash: '',
  meta: {},
}

export function createMockRouter(overrides = {}) {
  return {
    push: vi.fn(),
    replace: vi.fn(),
    go: vi.fn(),
    back: vi.fn(),
    forward: vi.fn(),
    ...overrides,
  }
}

export function createMockRoute(overrides = {}) {
  return {
    ...defaultRoute,
    ...overrides,
  }
}

// Para frameworks que usam hooks:
export const mockUseRouter = () => createMockRouter()
export const mockUseRoute = () => createMockRoute()
```

### 6. Mock de i18n/Tradução

```javascript
// src/test/unit/__mocks__/i18n.js

import { vi } from 'vitest'

/**
 * Mock genérico para sistemas de tradução
 * A função t() retorna a própria key ou interpola parâmetros
 */
export function createMockTranslation(overrides = {}) {
  return {
    t: vi.fn((key, params) => {
      if (params && typeof params === 'object') {
        let result = key
        Object.entries(params).forEach(([k, v]) => {
          result = result.replace(`{${k}}`, v)
          result = result.replace(`{{${k}}}`, v) // Suporte a diferentes formatos
        })
        return result
      }
      return key
    }),
    locale: 'en',
    changeLanguage: vi.fn(),
    ...overrides,
  }
}

// Para React i18next
export const mockUseTranslation = () => ({
  t: createMockTranslation().t,
  i18n: { language: 'en', changeLanguage: vi.fn() },
})

// Para Vue i18n
export const mockUseI18n = () => createMockTranslation()
```

### 7. Index de Exports

```javascript
// src/test/unit/index.js

/**
 * Exports centralizados de todos os utilitários de teste
 * Permite imports limpos: import { renderWithProviders, createMockUser } from 'test/unit'
 */

// Helpers
export { flushPromises } from './__helpers__/flush-promises'
export { renderWithProviders } from './__helpers__/render-with-providers'
export {
  createMockService,
  mockSuccess,
  mockError,
  mockPending,
} from './__helpers__/mock-service-factory'

// Factories
export { createMockUser, createMockUsers, createPaginatedResponse } from './__helpers__/factories/user.factory'

// Mocks
export { createMockRouter, createMockRoute } from './__mocks__/router'
export { createMockTranslation } from './__mocks__/i18n'
```

---

## Padrões de Teste

### Estrutura de Arquivo de Teste

```javascript
/**
 * [ComponentName] Tests
 * Descrição breve do que está sendo testado
 */
import { describe, it, expect, beforeEach, vi } from 'vitest'
import { screen, waitFor } from '@testing-library/[framework]'
import userEvent from '@testing-library/user-event'
import { renderWithProviders, createMockUser } from 'test/unit'
import { ComponentName } from './component-name'

// ============================================
// MOCKS DE MÓDULOS EXTERNOS
// ============================================
vi.mock('@/services/users.service', () => ({
  usersService: {
    getUsers: vi.fn(),
    createUser: vi.fn(),
  },
}))

import { usersService } from '@/services/users.service'

// ============================================
// SUITE DE TESTES
// ============================================
describe('ComponentName', () => {
  let user

  // Setup executado antes de cada teste
  beforeEach(() => {
    vi.clearAllMocks()
    user = userEvent.setup()

    // Configurar mocks padrão
    usersService.getUsers.mockResolvedValue({
      data: [createMockUser()],
      error: null,
    })
  })

  // --------------------------------------------
  // RENDERING
  // --------------------------------------------
  describe('Rendering', () => {
    it('should render initial state correctly', async () => {
      renderWithProviders(<ComponentName />)
      
      expect(screen.getByRole('heading', { name: /users/i })).toBeInTheDocument()
    })

    it('should render loading state', async () => {
      // Simular request pendente
      usersService.getUsers.mockImplementation(() => new Promise(() => {}))
      
      renderWithProviders(<ComponentName />)
      
      expect(screen.getByRole('progressbar')).toBeInTheDocument()
    })

    it('should render empty state when no data', async () => {
      usersService.getUsers.mockResolvedValue({ data: [], error: null })
      
      renderWithProviders(<ComponentName />)
      
      await waitFor(() => {
        expect(screen.getByText(/no users found/i)).toBeInTheDocument()
      })
    })
  })

  // --------------------------------------------
  // USER INTERACTIONS
  // --------------------------------------------
  describe('User Interactions', () => {
    it('should handle form submission', async () => {
      renderWithProviders(<ComponentName />)

      // Preencher form
      await user.type(screen.getByLabelText(/name/i), 'John Doe')
      await user.type(screen.getByLabelText(/email/i), 'john@example.com')
      
      // Submeter
      await user.click(screen.getByRole('button', { name: /submit/i }))

      // Verificar
      await waitFor(() => {
        expect(usersService.createUser).toHaveBeenCalledWith({
          name: 'John Doe',
          email: 'john@example.com',
        })
      })
    })

    it('should filter list when searching', async () => {
      renderWithProviders(<ComponentName />)

      await waitFor(() => {
        expect(screen.queryByRole('progressbar')).not.toBeInTheDocument()
      })

      await user.type(screen.getByPlaceholderText(/search/i), 'john')

      // Verificar que a busca foi aplicada
      expect(screen.getByDisplayValue('john')).toBeInTheDocument()
    })
  })

  // --------------------------------------------
  // API INTEGRATION
  // --------------------------------------------
  describe('API Integration', () => {
    it('should fetch data on mount', async () => {
      renderWithProviders(<ComponentName />)

      await waitFor(() => {
        expect(usersService.getUsers).toHaveBeenCalledTimes(1)
      })
    })

    it('should display data from API', async () => {
      const mockUser = createMockUser({ name: 'Jane Doe' })
      usersService.getUsers.mockResolvedValue({ data: [mockUser], error: null })

      renderWithProviders(<ComponentName />)

      await waitFor(() => {
        expect(screen.getByText('Jane Doe')).toBeInTheDocument()
      })
    })
  })

  // --------------------------------------------
  // ERROR HANDLING
  // --------------------------------------------
  describe('Error Handling', () => {
    it('should display error message on API failure', async () => {
      usersService.getUsers.mockResolvedValue({
        data: null,
        error: 'Failed to load users',
      })

      renderWithProviders(<ComponentName />)

      await waitFor(() => {
        expect(screen.getByRole('alert')).toHaveTextContent(/failed to load/i)
      })
    })

    it('should show validation errors on invalid input', async () => {
      renderWithProviders(<ComponentName />)

      // Submeter sem preencher campos obrigatórios
      await user.click(screen.getByRole('button', { name: /submit/i }))

      await waitFor(() => {
        expect(screen.getByText(/name is required/i)).toBeInTheDocument()
      })
    })
  })

  // --------------------------------------------
  // ACCESSIBILITY
  // --------------------------------------------
  describe('Accessibility', () => {
    it('should have proper heading hierarchy', async () => {
      renderWithProviders(<ComponentName />)

      const heading = screen.getByRole('heading', { level: 1 })
      expect(heading).toBeInTheDocument()
    })

    it('should support keyboard navigation', async () => {
      renderWithProviders(<ComponentName />)

      const button = screen.getByRole('button', { name: /submit/i })
      
      await user.tab()
      // Verificar que o focus está no elemento esperado
      expect(button).toHaveFocus()
    })

    it('should have proper ARIA attributes', async () => {
      renderWithProviders(<ComponentName />)

      const dialog = screen.getByRole('dialog')
      expect(dialog).toHaveAttribute('aria-labelledby')
    })
  })
})
```

---

## Padrões de Mock

### 1. Mock de Módulos

```javascript
// Mock completo de um módulo
vi.mock('@/services/api.service', () => ({
  apiService: {
    get: vi.fn(),
    post: vi.fn(),
    put: vi.fn(),
    delete: vi.fn(),
  },
}))

// Mock parcial (mantém implementação original de alguns métodos)
vi.mock('@/utils/helpers', async () => {
  const actual = await vi.importActual('@/utils/helpers')
  return {
    ...actual,
    formatDate: vi.fn((date) => 'mocked-date'),
  }
})
```

### 2. Mock de Hooks/Composables

```javascript
// vi.hoisted garante que o mock está disponível antes do vi.mock
const mockHook = vi.hoisted(() => ({
  data: { value: [] },
  isLoading: { value: false },
  error: { value: null },
  refetch: vi.fn(),
}))

vi.mock('@/hooks/useUsers', () => ({
  useUsers: () => mockHook,
}))

// Nos testes, modifique o mock conforme necessário:
it('should show loading state', () => {
  mockHook.isLoading.value = true
  renderWithProviders(<Component />)
  expect(screen.getByRole('progressbar')).toBeInTheDocument()
})
```

### 3. Mock de Componentes Filhos

```javascript
// Stub simples
vi.mock('./child-component', () => ({
  ChildComponent: () => <div data-testid="child-stub">Child Content</div>,
}))

// Stub com props
vi.mock('./complex-child', () => ({
  ComplexChild: ({ onSubmit, title }) => (
    <div data-testid="complex-child">
      <span>{title}</span>
      <button onClick={() => onSubmit({ id: 1 })}>Submit</button>
    </div>
  ),
}))
```

### 4. Mock de Serviços de UI (Toast, Dialog, etc.)

```javascript
const mockToast = vi.hoisted(() => ({
  show: vi.fn(),
  success: vi.fn(),
  error: vi.fn(),
  warning: vi.fn(),
}))

vi.mock('@/hooks/useToast', () => ({
  useToast: () => mockToast,
}))

// Verificar no teste:
it('should show success toast', async () => {
  // ... ação que dispara toast
  
  await waitFor(() => {
    expect(mockToast.success).toHaveBeenCalledWith('User created successfully')
  })
})
```

---

## Queries do Testing Library

### Hierarquia de Preferência

```javascript
// 1. getByRole - MELHOR (acessibilidade)
screen.getByRole('button', { name: /submit/i })
screen.getByRole('textbox', { name: /email/i })
screen.getByRole('heading', { level: 1, name: /welcome/i })
screen.getByRole('checkbox', { checked: true })
screen.getByRole('combobox') // select
screen.getByRole('listbox') // dropdown aberto
screen.getByRole('option', { name: /option 1/i })

// 2. getByLabelText - ÓTIMO (forms)
screen.getByLabelText(/email address/i)
screen.getByLabelText(/remember me/i)

// 3. getByPlaceholderText - BOM
screen.getByPlaceholderText(/search.../i)

// 4. getByText - OK (conteúdo estático)
screen.getByText(/welcome to the app/i)

// 5. getByDisplayValue - OK (valor atual de input)
screen.getByDisplayValue('current value')

// 6. getByAltText - OK (imagens)
screen.getByAltText(/user avatar/i)

// 7. getByTitle - OK
screen.getByTitle(/close/i)

// 8. getByTestId - ÚLTIMO RECURSO
screen.getByTestId('custom-element')
```

### Variantes de Query

```javascript
// getBy - Lança erro se não encontrar (síncrono)
screen.getByRole('button')

// queryBy - Retorna null se não encontrar (para verificar ausência)
expect(screen.queryByRole('progressbar')).not.toBeInTheDocument()

// findBy - Aguarda elemento aparecer (assíncrono, retorna Promise)
const button = await screen.findByRole('button')

// getAllBy/queryAllBy/findAllBy - Para múltiplos elementos
const buttons = screen.getAllByRole('button')
expect(buttons).toHaveLength(3)
```

---

## Assertions Comuns

### DOM Elements

```javascript
// Presença e visibilidade
expect(element).toBeInTheDocument()
expect(element).toBeVisible()
expect(element).not.toBeInTheDocument()

// Conteúdo
expect(element).toHaveTextContent('text')
expect(element).toHaveTextContent(/partial/i)
expect(element).toBeEmptyDOMElement()

// Estado
expect(element).toBeDisabled()
expect(element).toBeEnabled()
expect(element).toBeRequired()
expect(element).toBeValid()
expect(element).toBeInvalid()
expect(element).toHaveFocus()

// Atributos
expect(element).toHaveAttribute('aria-label', 'Close')
expect(element).toHaveAttribute('type', 'submit')
expect(element).toHaveClass('active')
expect(element).toHaveStyle({ display: 'none' })

// Formulários
expect(input).toHaveValue('text value')
expect(checkbox).toBeChecked()
expect(select).toHaveDisplayValue('Option 1')
```

### Mock Functions

```javascript
// Chamadas
expect(mockFn).toHaveBeenCalled()
expect(mockFn).toHaveBeenCalledTimes(2)
expect(mockFn).toHaveBeenCalledWith('arg1', 'arg2')
expect(mockFn).toHaveBeenLastCalledWith('lastArg')
expect(mockFn).not.toHaveBeenCalled()

// Ordem de chamadas
expect(mockFn).toHaveBeenNthCalledWith(1, 'firstCall')
expect(mockFn).toHaveBeenNthCalledWith(2, 'secondCall')

// Matching parcial
expect(mockFn).toHaveBeenCalledWith(
  expect.objectContaining({ id: 1 })
)
expect(mockFn).toHaveBeenCalledWith(
  expect.stringContaining('partial')
)
```

### Async Assertions

```javascript
// waitFor - Aguarda condição
await waitFor(() => {
  expect(screen.getByText('Loaded')).toBeInTheDocument()
})

// waitFor com opções
await waitFor(
  () => expect(mockFn).toHaveBeenCalled(),
  { timeout: 3000 }
)

// waitForElementToBeRemoved
await waitForElementToBeRemoved(() => screen.queryByText('Loading'))

// findBy (já inclui waitFor internamente)
const element = await screen.findByRole('alert')
expect(element).toHaveTextContent('Error')
```

---

## Boas Práticas

### 1. Padrão AAA (Arrange-Act-Assert)

```javascript
it('should update user name', async () => {
  // ARRANGE - Configurar estado inicial
  const user = userEvent.setup()
  renderWithProviders(<UserForm userId="123" />)
  
  await waitFor(() => {
    expect(screen.queryByRole('progressbar')).not.toBeInTheDocument()
  })

  // ACT - Executar ação
  await user.clear(screen.getByLabelText(/name/i))
  await user.type(screen.getByLabelText(/name/i), 'New Name')
  await user.click(screen.getByRole('button', { name: /save/i }))

  // ASSERT - Verificar resultado
  await waitFor(() => {
    expect(mockUpdateUser).toHaveBeenCalledWith('123', { name: 'New Name' })
  })
})
```

### 2. Um Assert Lógico por Teste

```javascript
// ✅ BOM - Foco único
it('should disable submit button while loading', async () => {
  renderWithProviders(<Form isLoading={true} />)
  expect(screen.getByRole('button', { name: /submit/i })).toBeDisabled()
})

it('should enable submit button when not loading', async () => {
  renderWithProviders(<Form isLoading={false} />)
  expect(screen.getByRole('button', { name: /submit/i })).toBeEnabled()
})

// ❌ RUIM - Múltiplos cenários misturados
it('should handle loading state', async () => {
  const { rerender } = renderWithProviders(<Form isLoading={true} />)
  expect(screen.getByRole('button')).toBeDisabled()
  
  rerender(<Form isLoading={false} />)
  expect(screen.getByRole('button')).toBeEnabled()
})
```

### 3. Evitar Lógica nos Testes

```javascript
// ❌ RUIM - Lógica condicional no teste
it('should handle items', async () => {
  const items = [1, 2, 3]
  renderWithProviders(<List items={items} />)
  
  for (const item of items) {
    if (item > 1) {
      expect(screen.getByText(item.toString())).toBeInTheDocument()
    }
  }
})

// ✅ BOM - Teste direto e explícito
it('should render all items in the list', async () => {
  renderWithProviders(<List items={[1, 2, 3]} />)
  
  expect(screen.getByText('1')).toBeInTheDocument()
  expect(screen.getByText('2')).toBeInTheDocument()
  expect(screen.getByText('3')).toBeInTheDocument()
})
```

### 4. Nomenclatura Descritiva

```javascript
// ✅ BOM - Descreve o comportamento esperado
it('should display error message when email is invalid')
it('should redirect to login page after logout')
it('should call API with correct parameters when form is submitted')

// ❌ RUIM - Vago ou técnico demais
it('works')
it('handles click')
it('test email validation')
```

### 5. Setup Limpo

```javascript
describe('UserList', () => {
  // Setup compartilhado
  let user
  const mockUsers = [createMockUser(), createMockUser()]

  beforeEach(() => {
    vi.clearAllMocks()
    user = userEvent.setup()
    
    // Mock padrão que funciona para maioria dos testes
    usersService.getUsers.mockResolvedValue({ data: mockUsers, error: null })
  })

  // Testes que precisam de setup diferente fazem override
  it('should handle empty list', async () => {
    usersService.getUsers.mockResolvedValue({ data: [], error: null })
    // ...
  })
})
```

---

## Testes de Schemas de Validação

```javascript
/**
 * userForm.schema.test.js
 * Teste de schemas de validação (Zod, Yup, etc.)
 */
import { describe, it, expect } from 'vitest'
import { userFormSchema } from './userForm.schema'

describe('userFormSchema', () => {
  describe('email field', () => {
    it('should reject empty email', () => {
      const result = userFormSchema.safeParse({ email: '', name: 'John' })
      
      expect(result.success).toBe(false)
      expect(result.error.issues).toContainEqual(
        expect.objectContaining({ path: ['email'] })
      )
    })

    it('should reject invalid email format', () => {
      const result = userFormSchema.safeParse({ email: 'invalid', name: 'John' })
      
      expect(result.success).toBe(false)
    })

    it('should accept valid email', () => {
      const result = userFormSchema.safeParse({ 
        email: 'john@example.com', 
        name: 'John' 
      })
      
      expect(result.success).toBe(true)
    })
  })

  describe('complete form', () => {
    it('should accept valid complete form', () => {
      const validData = {
        email: 'john@example.com',
        name: 'John Doe',
        age: 25,
      }
      
      const result = userFormSchema.safeParse(validData)
      
      expect(result.success).toBe(true)
      expect(result.data).toEqual(validData)
    })
  })
})
```

---

## Testes de Hooks/Composables

```javascript
/**
 * useCounter.test.js
 * Teste de custom hooks/composables
 */
import { describe, it, expect } from 'vitest'
import { renderHook, act } from '@testing-library/react' // ou vue-testing-library
import { useCounter } from './useCounter'

describe('useCounter', () => {
  it('should initialize with default value', () => {
    const { result } = renderHook(() => useCounter())
    
    expect(result.current.count).toBe(0)
  })

  it('should initialize with provided value', () => {
    const { result } = renderHook(() => useCounter(10))
    
    expect(result.current.count).toBe(10)
  })

  it('should increment count', () => {
    const { result } = renderHook(() => useCounter())

    act(() => {
      result.current.increment()
    })

    expect(result.current.count).toBe(1)
  })

  it('should decrement count', () => {
    const { result } = renderHook(() => useCounter(5))

    act(() => {
      result.current.decrement()
    })

    expect(result.current.count).toBe(4)
  })

  it('should reset to initial value', () => {
    const { result } = renderHook(() => useCounter(10))

    act(() => {
      result.current.increment()
      result.current.increment()
      result.current.reset()
    })

    expect(result.current.count).toBe(10)
  })
})
```

---

## Testes de Funções Utilitárias

```javascript
/**
 * format.utils.test.js
 * Teste de funções puras
 */
import { describe, it, expect } from 'vitest'
import { formatCurrency, formatDate, capitalize, truncate } from './format.utils'

describe('format.utils', () => {
  describe('formatCurrency', () => {
    it('should format number as USD currency', () => {
      expect(formatCurrency(1234.56)).toBe('$1,234.56')
    })

    it('should handle zero', () => {
      expect(formatCurrency(0)).toBe('$0.00')
    })

    it('should handle negative numbers', () => {
      expect(formatCurrency(-50)).toBe('-$50.00')
    })

    it('should return empty string for null/undefined', () => {
      expect(formatCurrency(null)).toBe('')
      expect(formatCurrency(undefined)).toBe('')
    })
  })

  describe('truncate', () => {
    it('should not truncate text shorter than max length', () => {
      expect(truncate('Hello', 10)).toBe('Hello')
    })

    it('should truncate text longer than max length', () => {
      expect(truncate('Hello World', 5)).toBe('Hello...')
    })

    it('should handle empty string', () => {
      expect(truncate('', 10)).toBe('')
    })
  })
})
```

---

## Checklist de Implementação

### Setup Inicial

- [ ] Instalar dependências de teste
- [ ] Configurar test runner (vitest.config.js ou jest.config.js)
- [ ] Criar `src/test/setup.js` com configuração global
- [ ] Configurar path aliases (`test/unit` → `src/test/unit`)
- [ ] Adicionar scripts no package.json

### Estrutura de Utilitários

- [ ] Criar `src/test/unit/` directory
- [ ] Implementar `__helpers__/flush-promises.js`
- [ ] Implementar `__helpers__/render-with-providers.js`
- [ ] Implementar `__helpers__/mock-service-factory.js`
- [ ] Criar factories de dados (`__helpers__/factories/`)
- [ ] Implementar mocks reutilizáveis (`__mocks__/`)
- [ ] Criar `index.js` com exports centralizados

### Configuração de Ambiente

```json
// package.json scripts
{
  "scripts": {
    "test": "vitest",
    "test:watch": "vitest --watch",
    "test:coverage": "vitest --coverage",
    "test:ui": "vitest --ui"
  }
}
```

```json
// tsconfig.json ou jsconfig.json paths
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"],
      "test/*": ["./src/test/*"]
    }
  }
}
```

---

## Objetivo Final

Uma infraestrutura de testes que:

- ✅ **Testa comportamento visível**, não implementação interna
- ✅ **É agnóstica de framework** - mesmos conceitos aplicam a React, Vue, Angular, etc.
- ✅ **Fornece confiança** nas mudanças de código
- ✅ **Detecta regressões** cedo no ciclo de desenvolvimento
- ✅ **Serve como documentação viva** do comportamento esperado
- ✅ **Segue princípios do Testing Library** para testes centrados no usuário
- ✅ **Valida acessibilidade** através de queries semânticas
- ✅ **É fácil de manter** com utilitários reutilizáveis
- ✅ **É isolada** - cada teste roda independentemente
- ✅ **É rápida** - mocks apropriados evitam dependências externas
