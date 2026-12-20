# How to Use Advanced Typing Patterns in ArkTS Effectively

HarmonyOS smart watch codelab about type-level programming. The watch UI is a single static page ("Advanced Typing", "Explore the types folder to see examples"); the substance is in plain TypeScript files under `entry/src/main/ets/types/` (branded types, conditional types, mapped types, template literal types, utility types) and a mock `UserService` that uses them on a small user domain. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS page with ArkUI (Stage model) plus `.ts` files for the type examples |
| SDK | HarmonyOS 5.1.0(18), compatible (`build-profile.json5`; no target set) |
| Kits | ArkUI, Ability Kit, Performance Analysis Kit (template ability only) |
| Permissions | None |
| Bundle name | `com.hmosdemos.wearable.how_to_use_advanced_typing` |
| Linter | `code-linter.json5`: `@performance/recommended`, `@typescript-eslint/recommended`, security rules, `.ets` files only |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Static info page; imports none of the type files |
| `entry/src/main/ets/types/branded-types.ts` | `Brand<T, B>`, `UserId`, `ValidatedEmail`, `Age`, constructors and type guards |
| `entry/src/main/ets/types/conditional-types.ts` | `ApiResponse<T>` union, `IsString`, `ValidatedField`, `StringFields`, `NumberFields` |
| `entry/src/main/ets/types/mapped-types.ts` | `DeepReadonly`, `DeepPartial`, `ValidatedFields`, `FieldState`, `Nullable` |
| `entry/src/main/ets/types/template-types.ts` | Template literal types for event handlers, endpoints, cache keys, loading states |
| `entry/src/main/ets/types/user-types.ts` | `User` interface and `Pick`/`Omit`/`Partial`/`Record` derivatives |
| `entry/src/main/ets/types/utility-types.ts` | `Parameters`, `ReturnType`, `NonNullable` on declared functions |
| `entry/src/main/ets/services/user-service.ts` | Mock `UserService` returning `ApiResponse` values from an in-memory list |

## Notes

- The examples are `.ts`, not `.ets`, because ArkTS forbids conditional, mapped and template literal types, `any` and `unique symbol`. Keep them in `.ts`; importing them into `.ets` code is allowed, using those constructs in `.ets` is not.
- Nothing in the app imports the `types/` or `services/` files, so they are reference code that the running app never executes.
- The mock emails (`johnatexamplecom` …) are not valid addresses and fail `createValidatedEmail`.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch, the emulator or the Previewer. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
