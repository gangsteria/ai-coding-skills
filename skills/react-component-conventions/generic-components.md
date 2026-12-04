# Generic Components

The props interface and the component take the same type parameter, so the caller's type flows through the props and back out of the callback:

```tsx
interface SegmentedChoiceProps<Choice extends string> {
    segments: { value: Choice; label: string }[];
    chosen: Choice;
    onChoose: (choice: Choice) => void;
}

export const SegmentedChoice = <Choice extends string>({
    segments,
    chosen,
    onChoose,
}: SegmentedChoiceProps<Choice>) => (
    <div role="group">
        {segments.map(({ value, label }) => (
            <button
                key={value}
                type="button"
                aria-pressed={value === chosen}
                onClick={() => onChoose(value)}
            >
                {label}
            </button>
        ))}
    </div>
);
```

The call site passes its own type and its state setter as they are, with no `as` cast:

```tsx
import { useState } from "react";
import type { FC } from "react";

import { SegmentedChoice } from "./SegmentedChoice";

type Density = "compact" | "roomy";

export const DensityPicker: FC = () => {
    const [density, setDensity] = useState<Density>("compact");

    return (
        <SegmentedChoice
            segments={[
                { value: "compact", label: "Compact" },
                { value: "roomy", label: "Roomy" },
            ]}
            chosen={density}
            onChoose={setDensity}
        />
    );
};
```

In a `.tsx` file a bare `<Choice>` parses as a JSX tag. Constrain the parameter (`<Choice extends string>`), or when no constraint fits, write a trailing comma (`<Choice,>`).

Only the declaration differs: the props interface's name and locality, the hook, the Service file, and the layout follow the same rules as any other component.
