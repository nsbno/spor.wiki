En viktig bit av utviklingen er å skrive tester. Her er en rask guide til hvordan du skal skrive tester.

## Hvordan tester vi?

Vi bruker [Vitest](https://vitest.dev/), [Testing Library](https://testing-library.com/docs/react-testing-library/intro/) og [Axe](https://github.com/chaance/vitest-axe) til å teste koden i Spor. Det er en flott kombinasjon, som gjør det enkelt å skrive universelt utformet kode. Om du ikke har brukt disse verktøyene før, anbefaler vi å ta en rask titt på dokumentasjonen til de respektive bibliotekene.

For å skrive din første test, finn litt kode du vil teste – f.eks. `Button.tsx` – og lag en ny fil `Button.test.tsx` i samme mappe. Så kan du lime inn dette (eller skrive det selv, selvfølgelig):

```tsx
import { act, render } from "@testing-library/react";
import React from "react";
import { axe } from "vitest-axe";

describe("<Button />", () => {
  it("", async () => {
    // TODO: Skriv test!
  });
});
```

En enkel test av en knapp kan være noe slikt:

```tsx
import { vi } from "vitest";
import { act, render } from "@testing-library/react";
import React from "react";
import { axe } from "vitest-axe";

describe("<Button />", () => {
  it("works like a button", async () => {
    const handleClick = vi.fn();
    const { container, getByRole } = render(
      <Button variant="primary" onClick={handleClick}>
        Click me
      </Button>
    );
    getByRole("button").click();
    expect(handleClick).toHaveBeenCalled();
  });
});
```

## Hva med Axe?

Axe er et verktøy for å sjekke at koden din er universelt utformet. Her er et eksempel på hvordan du kan teste nettopp det:

```tsx
it("is accessible", async () => {
  const { container } = render(<Button variant="primary">Click me</Button>);
  expect(await axe(container)).toHaveNoViolations();
});
```

Det kan være smart å kjøre denne expect-en flere ganger i samme test, i forskjellige states etc.

## Hvor mye burde jeg teste?

Testing er vel og bra, men det er ingen poeng i å ha full testdekning. Det kommer til å komme i veien for refaktorering og skape mer trøbbel enn det er verdt.

Istedenfor anbefaler vi at du skriver få, men brede tester som sjekker mesteparten av de viktigste kodeveiene med få linjer test.

## Hvordan legger jeg til støtte for testing i pakker som ikke har det?

Enn så lenge har ikke alle pakker støtte for testing. [Her er et eksempel](https://github.com/nsbno/spor/pull/495) på hvordan du kan legge det til.