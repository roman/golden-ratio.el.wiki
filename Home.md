Welcome to the golden-ratio.el wiki!

# Tips

Work with ediff and helm

``` emacs-lisp
(eval-after-load "golden-ratio"
  '(progn
     (add-to-list 'golden-ratio-exclude-modes "ediff-mode")
     (add-to-list 'golden-ratio-inhibit-functions 'pl/ediff-comparison-buffer-p)
     (add-to-list 'golden-ratio-inhibit-functions 'pl/helm-alive-p)))

(defun pl/ediff-comparison-buffer-p ()
  (if (boundp 'ediff-this-buffer-ediff-sessions)
      (progn
        (balance-windows)
        ediff-this-buffer-ediff-sessions)))

(defun pl/helm-alive-p ()
  (and (boundp 'helm-alive-p)
       (symbol-value 'helm-alive-p)))
```