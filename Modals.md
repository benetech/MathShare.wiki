## Library: https://github.com/davidtheclark/react-aria-modal

## Version: 3.0.1

## Code:
Main file: https://github.com/benetech/MathShare/blob/development/src/components/ModalContainer/index.js
Modal Directory: https://github.com/benetech/MathShare/tree/development/src/components/ModalContainer/components

## Usage / Quirks:
### 1. Focus on opening modal
By default the first child in the modal is focused when the modal opens, but it can be customized (ref - https://github.com/davidtheclark/react-aria-modal#initialfocus). Currently we are manually focusing the header from within redux saga, it can be changed to use this option to avoid any conflicts with the library.
### 2. Focus trap in modal
react-aria-modal uses focus-trap (https://github.com/davidtheclark/focus-trap) library to trap focus within the modal, it can be disabled using the following option (https://github.com/davidtheclark/react-aria-modal#focustrappaused)

## Current modals in MathShare
WIP