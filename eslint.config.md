```js
// Dependencies: eslint (>=9.22), @eslint/js, typescript-eslint, eslint-plugin-playwright, eslint-plugin-n
//
// Source rule files (referenced in comments below as [file]):
//   [LE]  skills/playwright-best-practises/locators-and-assertions.md
//   [TD]  skills/playwright-best-practises/test-data-isolation-between-parallel-workers.md
//   [AF]  skills/typescript-rules/Async Functions.md
//   [BL]  skills/typescript-rules/Blank Lines.md
//   [CM]  skills/typescript-rules/Comments.md
//   [CL]  skills/typescript-rules/Conditional logic.md
//   [FD]  skills/typescript-rules/Function Design.md
//   [CCP] skills/clean-code-playwright.md
//   [CCT] skills/clean-code-typescript.md
//   [BASE] baseline recommended by ESLint / typescript-eslint (not from the rule files)
//
// Rules in this file that intentionally go beyond or against ESLint/Playwright defaults
// (they come from the rule files and are marked "[doc-driven]"):
//   - only BUG-123 / TODO / FIXME comments [CM]
//   - no `switch` outside *.factory.ts [CCT Fixed sets 5, CL 5]
//   - no tsconfig path aliases [CCT Convention over configuration]
//   - no blank lines inside functions outside specs/fixtures [BL]
//   - locators only in pages/components, no raw locators, no .first()/.nth() [LE, CCP]
//
// ESLint cannot verify (review manually): verb-only function names, single level of
// abstraction, queries not changing state, "silent fallbacks", API-only test data [TD 2, 4],
// worker fixture naming [TD 1], test.step usage and test titles [CCP], retries in config [CCP],
// `data-testid` attribute and "do not touch test ids in the app" [LE], which locators are
// exposed [LE 2-3], polymorphism thresholds [CL 3], file naming (LoginPage.ts vs login.page.ts
// conflict between docs).

import { defineConfig } from 'eslint/config';
import js from '@eslint/js';
import tseslint from 'typescript-eslint';
import playwright from 'eslint-plugin-playwright';
import nodePlugin from 'eslint-plugin-n';

// ---------------------------------------------------------------------------
// Local rules (things core ESLint has no rule for)
// ---------------------------------------------------------------------------
const localPlugin = {
  rules: {
    // [BL 1-2] [doc-driven] blank lines inside functions signal blocks that should be extracted.
    // Blank lines inside template literals are ignored.
    'no-blank-lines-in-functions': {
      meta: {
        type: 'suggestion',
        schema: [],
        messages: {
          blank: 'Blank line inside a function: extract the logical block into a well-named function.',
        },
      },
      create(context) {
        const lines = context.sourceCode.lines;
        const bodies = [];
        const templates = [];
        const collectBody = (node) => {
          if (node.body.type === 'BlockStatement') {
            bodies.push(node.body);
          }
        };
        const isInsideTemplate = (line) =>
          templates.some((template) => line > template.loc.start.line && line < template.loc.end.line);

        return {
          FunctionDeclaration: collectBody,
          FunctionExpression: collectBody,
          ArrowFunctionExpression: collectBody,
          TemplateLiteral: (node) => templates.push(node),
          'Program:exit'() {
            const reported = new Set();
            for (const body of bodies) {
              for (let line = body.loc.start.line + 1; line < body.loc.end.line; line++) {
                const isBlank = lines[line - 1].trim() === '';
                if (isBlank && !reported.has(line) && !isInsideTemplate(line)) {
                  reported.add(line);
                  context.report({
                    loc: { start: { line, column: 0 }, end: { line, column: 0 } },
                    messageId: 'blank',
                  });
                }
              }
            }
          },
        };
      },
    },

    // [CM 1-4] [doc-driven] only BUG-123: reason, TODO and FIXME comments are valid.
    // Tooling comments are tolerated: `eslint-*` directives and `@ts-expect-error <description>`
    // (matches @typescript-eslint/ban-ts-comment below).
    'only-allowed-comments': {
      meta: {
        type: 'suggestion',
        schema: [],
        messages: {
          forbidden:
            'Use self-explanatory code instead of comments. Allowed: "BUG-123: reason", "TODO", "FIXME".',
        },
      },
      create(context) {
        const allowed = /^(BUG-\d+:|TODO|FIXME|eslint-|@ts-expect-error\s+\S)/;
        return {
          Program() {
            for (const comment of context.sourceCode.getAllComments()) {
              if (comment.type !== 'Shebang' && !allowed.test(comment.value.trim())) {
                context.report({ loc: comment.loc, messageId: 'forbidden' });
              }
            }
          },
        };
      },
    },
  },
};

// ---------------------------------------------------------------------------
// no-restricted-syntax building blocks.
// Flat config REPLACES (does not merge) a rule's options between blocks, so each
// file scope below composes its own full list from these groups.
// Selectors on method names only match calls whose receiver is a member/call chain
// (`loginPage.submitButton.click()`), not direct page-object method calls
// (`loginPage.click()`), to limit false positives.
// ---------------------------------------------------------------------------
const chainedReceiver = 'CallExpression[callee.object.type=/^(MemberExpression|CallExpression)$/]';

const baseSyntax = [
  // [FD 1] function names describe a single action, no "And"
  {
    selector: 'FunctionDeclaration[id.name=/[a-z0-9]And[A-Z]/]',
    message: 'Function name describes more than one action ("And"). Split the function. [FD 1]',
  },
  {
    selector: 'MethodDefinition[key.name=/[a-z0-9]And[A-Z]/]',
    message: 'Method name describes more than one action ("And"). Split the method. [FD 1]',
  },
  {
    selector: 'VariableDeclarator[init.type=/FunctionExpression$/][id.name=/[a-z0-9]And[A-Z]/]',
    message: 'Function name describes more than one action ("And"). Split the function. [FD 1]',
  },

  // [CL Move decisions upstream 2] no boolean/mode parameters that switch behavior
  {
    selector: ':function > Identifier.params[typeAnnotation.typeAnnotation.type="TSBooleanKeyword"]',
    message: 'No boolean parameters that switch behavior. Write one function per path. [CL, FD]',
  },
  {
    selector:
      ':function > AssignmentPattern.params > Identifier.left[typeAnnotation.typeAnnotation.type="TSBooleanKeyword"]',
    message: 'No boolean parameters that switch behavior. Write one function per path. [CL, FD]',
  },

  // [CL Move decisions upstream 3] [LE 6] never inspect element state to decide what to do
  {
    selector: `${chainedReceiver}[callee.property.name=/^(isVisible|isHidden|isEnabled|isDisabled|isChecked|isEditable)$/]`,
    message:
      'Do not read element state. In tests use web-first assertions (toBeVisible etc.); in page objects do not branch on state. [CL, LE 6, CCP]',
  },

  // [FD 4] [CCP No workarounds 2] no swallowed errors (empty catch blocks: core `no-empty`)
  {
    selector: 'CallExpression[callee.property.name="catch"] > :function[body.type="BlockStatement"][body.body.length=0]',
    message: 'Do not swallow errors with an empty .catch(). [FD 4, CCP]',
  },

  // [CCP No workarounds 2] no test.fixme / test.fail (test.skip: playwright/no-skipped-test)
  {
    selector: 'CallExpression[callee.object.name="test"][callee.property.name=/^(fixme|fail)$/]',
    message: 'test.fixme/test.fail only when the person asks for it, with a defect link in the title. [CCP]',
  },

  // [CCT Fixed sets of values 4] explicit string value for every enum member, no const enum
  {
    selector: 'TSEnumDeclaration[const=true]',
    message: 'No const enum. [CCT Fixed sets of values 4]',
  },
  {
    selector: 'TSEnumMember:not([initializer.type="Literal"])',
    message: 'Give every enum member an explicit string value equal to the domain value. [CCT Fixed sets of values 4]',
  },
  {
    selector: 'TSEnumMember[initializer.raw=/^[0-9]/]',
    message: 'No numeric enums. [CCT Fixed sets of values 4]',
  },

  // [CCT Immutability] no mutation of object members via ++/--
  {
    selector: 'UpdateExpression > MemberExpression.argument',
    message: 'Do not mutate objects (user.age++). Create a new object instead. [CCT Immutability]',
  },
];

const conditionalSyntax = [
  // [CL Replacing conditionals 4] nested conditions and else-if chains are not allowed
  {
    selector: 'IfStatement IfStatement',
    message: 'No nested conditions or `else if` chains. Split into functions / let the caller decide. [CL 2-4]',
  },
  // [doc-driven] [CCT Fixed sets of values 5] [CL] no switch (use Record lookup or one function per value)
  {
    selector: 'SwitchStatement',
    message: 'No switch. Use a Record<Enum, ...> lookup or one function per value. Allowed only in *.factory.ts. [CCT 5, CL 5]',
  },
];

const enumDeclarationSyntax = [
  // [CCT Fixed sets of values 2-3] enums used across files live in /types
  {
    selector: 'TSEnumDeclaration',
    message: 'Enums live in /types. For a single-use set use a string literal union. [CCT Fixed sets of values 2-3]',
  },
];

const locatorCallSyntax = [
  // [LE 1-2] locators exist only inside page and component classes
  {
    selector: 'CallExpression[callee.property.name=/^(getBy[A-Za-z]+|locator|frameLocator)$/]',
    message: 'Locators belong only in page/component classes (/pages, /components). [LE 1-2, CCP]',
  },
];

const configSyntax = [
  // [CCT Single Source of Truth] URLs only in /config
  // (process.env is covered by `n/no-process-env`)
  {
    selector: 'Literal[value=/^https?:/]',
    message: 'No hardcoded URLs. Keep them in /config (single source of truth). [CCT]',
  },
];

const pageObjectSyntax = [
  // [LE 5] page objects and components contain no assertions
  {
    selector: 'CallExpression[callee.name="expect"], CallExpression[callee.object.name="expect"]',
    message: 'No assertions in page objects/components. Assertions live only in tests. [LE 5]',
  },
  // [LE "Good/Avoid (evaluated too early)"] locators are getters, not initialised fields
  // (supersedes the field example in CCP "POM")
  {
    selector: 'PropertyDefinition[value.type="CallExpression"][value.callee.property.name=/^(getBy[A-Za-z]+|locator)$/]',
    message: 'Define locators as getters, not fields (fields are evaluated too early). [LE "Good/Avoid"]',
  },
  // [LE 1-2] locators are private by default
  {
    selector:
      'PropertyDefinition[typeAnnotation.typeAnnotation.typeName.name="Locator"]:not([accessibility="private"])',
    message: 'Locators are private. Expose only through a getter that a test asserts on. [LE 1-3]',
  },
];

const specSyntax = [
  // [LE 3] never act on a locator in tests, interact through page object methods
  {
    selector: `${chainedReceiver}[callee.property.name=/^(click|dblclick|fill|check|uncheck|setChecked|type|press|pressSequentially|hover|focus|blur|clear|selectOption|setInputFiles|dragTo|tap|dispatchEvent)$/]`,
    message: 'No actions in tests. Interactions go through page object methods. [LE 3]',
  },
  // [LE 6] never read a value and compare it, use web-first matchers
  {
    selector: `${chainedReceiver}[callee.property.name=/^(textContent|innerText|innerHTML|inputValue|getAttribute|allTextContents|allInnerTexts|count|boundingBox)$/]`,
    message: 'Do not read a value and compare it. Use web-first matchers on the exposed locator. [LE 6]',
  },
];

const syntax = ({ conditionals = true, enums = true, locators = true, config = true } = {}, ...extra) => [
  'error',
  ...baseSyntax,
  ...(conditionals ? conditionalSyntax : []),
  ...(enums ? enumDeclarationSyntax : []),
  ...(locators ? locatorCallSyntax : []),
  ...(config ? configSyntax : []),
  ...extra,
];

// ---------------------------------------------------------------------------
// no-restricted-imports building blocks
// ---------------------------------------------------------------------------
// [TD 5] import test/expect from /fixtures, never from @playwright/test
const playwrightImportPath = {
  name: '@playwright/test',
  importNames: ['test', 'expect'],
  message: 'Import `test` and `expect` from /fixtures. [TD 5]',
};

// [doc-driven] [CCT Convention over configuration] no custom tsconfig path aliases
const aliasPattern = {
  group: ['@components/*', '@pages/*', '@fixtures/*', '@helpers/*', '@services/*', '@config/*', '@specs/*', '@/*'],
  message: 'Use relative imports; do not configure custom tsconfig paths. [CCT Convention over configuration]',
};

// [TD 3] direct DB access stays in /services and is used for cleanup in fixtures only
const dbPattern = {
  group: ['**/services/*.db', '**/services/*.db.ts'],
  message: 'Direct DB access is for fixture cleanup only, not for specs/pages/components. [TD 3]',
};

// ---------------------------------------------------------------------------
// Config
// ---------------------------------------------------------------------------
const specFiles = ['**/specs/**/*.ts', '**/*.spec.ts'];
const pageFiles = ['**/pages/**/*.ts', '**/components/**/*.ts'];
const configFiles = ['**/config/**/*.ts', 'playwright.config.ts'];

export default defineConfig([
  { ignores: ['node_modules/**', 'test-results/**', 'playwright-report/**', 'eslint.config.mjs'] },

  // -------------------------------------------------------------------------
  // All TypeScript files
  // -------------------------------------------------------------------------
  {
    files: ['**/*.ts'],
    // [BASE] ESLint + typescript-eslint recommended (type-checked). This already provides
    // no-floating-promises, await-thenable, prefer-const, no-var and the other recommended rules.
    extends: [js.configs.recommended, tseslint.configs.recommendedTypeChecked],
    languageOptions: {
      parserOptions: { projectService: true, tsconfigRootDir: import.meta.dirname },
    },
    plugins: {
      playwright,
      n: nodePlugin,
      local: localPlugin,
    },
    rules: {
      // [AF 1-3] no `return await`, except inside try-catch where it is required
      '@typescript-eslint/return-await': ['error', 'in-try-catch'],

      // [CM] only BUG-123 / TODO / FIXME comments
      'local/only-allowed-comments': 'error',
      // [CM] keeps @ts-expect-error only with a description; no ts-ignore / ts-nocheck
      '@typescript-eslint/ban-ts-comment': [
        'error',
        {
          'ts-expect-error': 'allow-with-description',
          'ts-ignore': true,
          'ts-nocheck': true,
          'ts-check': false,
        },
      ],

      // [FD 2] ideally <= 2 parameters, at most 3
      'max-params': ['error', 3],
      // [FD 3] <= 8 statements per function (approximation of "8 meaningful lines")
      'max-statements': ['error', 8],

      // [FD 4] [CCP No workarounds 2] no swallowed errors
      'no-empty': ['error', { allowEmptyCatch: false }],

      // [CL 4] no nested ternaries
      'no-nested-ternary': 'error',

      // [CCT Immutability]
      'no-param-reassign': ['error', { props: true }],
      // [BASE-addition] privately-held members never reassigned must be readonly
      '@typescript-eslint/prefer-readonly': 'error',

      // [CCT Fixed sets of values 2, 4] PascalCase enum names and members
      '@typescript-eslint/naming-convention': [
        'error',
        { selector: 'enum', format: ['PascalCase'] },
        { selector: 'enumMember', format: ['PascalCase'] },
      ],
      // [TD] type-only imports as in the fixtures example
      '@typescript-eslint/consistent-type-imports': 'error',

      // [CCP Manage Test Data 2] environment configuration only in /config (see config block)
      'n/no-process-env': 'error',

      // [CCP No workarounds 2] no fixed sleeps, force, hiding flakiness, skipping, weakened locators
      'playwright/no-wait-for-timeout': 'error',
      'playwright/no-force-option': 'error',
      'playwright/no-skipped-test': 'error',
      'playwright/no-focused-test': 'error',
      // [doc-driven] .first()/.last()/.nth() dodging strict mode
      'playwright/no-nth-methods': 'error',
      'playwright/no-networkidle': 'error',
      'playwright/no-page-pause': 'error',
      'playwright/no-wait-for-selector': 'error',
      'playwright/no-wait-for-navigation': 'error',
      'playwright/missing-playwright-await': 'error',
      'playwright/no-useless-await': 'error',
      'playwright/no-useless-not': 'error',
      'playwright/prefer-locator': 'error',

      // [doc-driven] [LE Locator order] never fall back to CSS / XPath
      'playwright/no-raw-locators': 'error',
      'playwright/no-element-handle': 'error',
      'playwright/no-eval': 'error',

      'no-restricted-syntax': syntax(),

      // [TD 5] [CCT Convention over configuration]
      'no-restricted-imports': ['error', { paths: [playwrightImportPath], patterns: [aliasPattern] }],
    },
  },

  // [BL] no blank lines inside functions.
  // Exceptions: specs ([BL] unit-test exception) and fixtures (setup/teardown blocks, see [TD] example).
  {
    files: ['**/*.ts'],
    ignores: [...specFiles, '**/fixtures/**'],
    rules: { 'local/no-blank-lines-in-functions': 'error' },
  },

  // -------------------------------------------------------------------------
  // Fixtures: the only place allowed to import test/expect from @playwright/test [TD 5]
  // -------------------------------------------------------------------------
  {
    files: ['**/fixtures/**/*.ts'],
    rules: {
      'no-restricted-imports': ['error', { patterns: [aliasPattern] }],
    },
  },

  // -------------------------------------------------------------------------
  // Page objects and components
  // -------------------------------------------------------------------------
  {
    files: pageFiles,
    rules: {
      // locator calls are allowed here; assertions, eager/public locator fields are not
      'no-restricted-syntax': syntax({ locators: false }, ...pageObjectSyntax),

      // [LE 1] locators at the top of the class: fields, constructor, getters, then methods
      '@typescript-eslint/member-ordering': [
        'error',
        { default: ['field', 'constructor', 'get', 'set', 'method'] },
      ],

      // [CCP Common mistakes] god page objects (20+ methods): file size is the proxy
      'max-lines': ['error', { max: 250, skipBlankLines: true, skipComments: true }],

      // [TD 3] no direct DB access
      'no-restricted-imports': ['error', { paths: [playwrightImportPath], patterns: [aliasPattern, dbPattern] }],
    },
  },

  // -------------------------------------------------------------------------
  // Specs
  // -------------------------------------------------------------------------
  {
    files: specFiles,
    rules: {
      // [CL 1] tests contain no conditional logic
      'playwright/no-conditional-in-test': 'error',
      'playwright/no-conditional-expect': 'error',
      // [LE 6] web-first assertions only
      'playwright/prefer-web-first-assertions': 'error',
      // [LE 4-5] every test asserts
      'playwright/expect-expect': 'error',
      'playwright/no-nested-step': 'error',

      'no-restricted-syntax': syntax({}, ...specSyntax),

      // [TD 3] no direct DB access
      'no-restricted-imports': ['error', { paths: [playwrightImportPath], patterns: [aliasPattern, dbPattern] }],
    },
  },

  // -------------------------------------------------------------------------
  // /types: enums are allowed here [CCT Fixed sets of values 2]
  // -------------------------------------------------------------------------
  {
    files: ['**/types/**/*.ts'],
    rules: {
      'no-restricted-syntax': syntax({ enums: false }),
    },
  },

  // -------------------------------------------------------------------------
  // /config and playwright.config.ts: the single place for URLs and process.env [CCT, CCP]
  // -------------------------------------------------------------------------
  {
    files: configFiles,
    rules: {
      'n/no-process-env': 'off',
      'no-restricted-syntax': syntax({ config: false }),
    },
  },

  // -------------------------------------------------------------------------
  // Factories: the one place that may map input to a variant [CL 5] [CCT 5]
  // -------------------------------------------------------------------------
  {
    files: ['**/*.factory.ts'],
    rules: {
      'no-restricted-syntax': syntax({ conditionals: false }),
      // [BASE] when switch is allowed, require it to cover every enum/union member
      '@typescript-eslint/switch-exhaustiveness-check': 'error',
    },
  },
]);
```